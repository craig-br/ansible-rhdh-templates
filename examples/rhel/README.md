# RHEL dynamic software template example

Repository overview: [README.md](../../README.md)

> **Unsupported example:** This sample is for learning and demonstration. Review, adapt, and test it before use; it is not a supported or production-ready solution.

This example uses an automation portal software template to launch an Ansible Automation Platform (AAP) job that patches Red Hat Enterprise Linux (RHEL) 8, 9, or 10 hosts. It can also reboot hosts and update a ServiceNow change ticket.

## Prerequisites

- Access to automation portal and Ansible Automation Platform (AAP), with permission to configure an AAP project and job template and to use the target inventory and credentials.
- A Git repository that AAP can access for the playbook and automation portal can access to import the software template. Separate repositories can be used.
- A test inventory with reachable RHEL 8, 9, or 10 hosts, configured package repositories, and a machine credential with privilege escalation.

## Files

- `rhel-patching-software-template.yaml`: the software template.
- `patch_rhel_instances.yml`: the playbook run by the AAP job template.

## Set up and run

1. **Prepare the example.** Put the example files in a Git repository accessible to AAP and automation portal. Replace the approval and compliance example links in the software template, and commit your changes.
2. **Configure the AAP job.** Create and sync a project from the repository. Create a job template named **RHEL instance patching** using `examples/rhel/patch_rhel_instances.yml`. Enable **Prompt on launch** for inventory, credentials, limit, and variables. Give users permission to launch the job and use its resources.
3. **Import the software template.** In automation portal, select **Templates → Add template**. Enter the Git URL for `examples/rhel/rhel-patching-software-template.yaml` in the repository, select **Analyze**, then **Import**. Grant users access to the imported template.
4. **Run it.** Open **RHEL dynamic software template**, select your inventory and credentials, and submit the request. Open the AAP job link to see the result.

If your job template has a different name, set `values.template` in the software template to match it. Ensure `metadata.name` is unique in the portal catalog. You can also set `spec.owner` to the catalog user or group maintaining the template. See [Add and launch custom self-service templates](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/develop-con_self_service_customize_template).

The inventory and credentials are selected independently; choose a machine credential that works for the selected hosts. Leaving **Specific hosts** blank targets all hosts in the inventory, subject to the job template and inventory configuration. Test with a controlled inventory: the playbook changes packages and can reboot hosts.

## What the template demonstrates

The snippets below are excerpts from `rhel-patching-software-template.yaml`; see the complete file for their surrounding structure.

### AAP resource pickers

The inventory field retrieves AAP resources; credential selection uses the same picker with `resource: credentials`. The review mask hides the expanded resource object.

```yaml
inventory:
  title: Inventory
  description: Select the AAP inventory containing the RHEL instances.
  ui:help: "Example: Production Linux. You must have access to the inventory in AAP."
  type: object
  required:
    - id
  additionalProperties: true
  properties:
    id:
      type: integer
  ui:backstage:
    review:
      mask: Selected (see previous step)
  resource: inventories
  ui:field: AAPResourcePicker
```

### Conditional fields and validation

Selecting specific packages reveals a required package name field. The other dependencies reveal exclusions, reboot approval and ServiceNow details.

```yaml
packageSelection:
  allOf:
    - if:
        required: [packageSelection]
        properties:
          packageSelection:
            const: specific
      then:
        required:
          - packageNames
        properties:
          packageNames:
            title: Package names
            type: string
            minLength: 1
            pattern: '.*\S.*'
            description: Enter package names separated by commas. Missing packages can be installed.
            ui:placeholder: "kernel,openssl"
```

### Reboot approval

When reboot is selected, the form requires confirmation and a nonblank approval note.

```yaml
rebootAfterPatch:
  allOf:
    - if:
        required: [rebootAfterPatch]
        properties:
          rebootAfterPatch:
            const: true
      then:
        required:
          - rebootApproval
          - rebootNote
        properties:
          rebootApproval:
            title: I have received approval to reboot
            description: "Review the [organization approval process](https://example.com/reboot-approval) before confirming."
            type: boolean
            enum: [true]
          rebootNote:
            title: Reboot approval note
            description: Enter the approval reference and any relevant details.
            ui:placeholder: "Example: CHG0012345 approved by the change manager."
            type: string
            minLength: 1
            pattern: '.*\S.*'
            ui:widget: textarea
```

### ServiceNow validation

Enabling the ServiceNow option reveals a ticket number and comment, with a pattern for each.

```yaml
updateTicket:
  allOf:
    - if:
        required: [updateTicket]
        properties:
          updateTicket:
            const: true
      then:
        required: [ticketNumber, ticketComment]
        properties:
          ticketNumber:
            title: ServiceNow change ticket number
            type: string
            pattern: '^CHG[0-9]+$'
            description: Enter CHG followed by digits only, for example CHG0012345.
            ui:placeholder: CHG0012345
          ticketComment:
            title: Comment to add to the ticket
            description: Enter a comment containing at least one non-space character.
            ui:placeholder: "Example: Approved security updates completed during the maintenance window."
            type: string
            minLength: 1
            pattern: '.*\S.*'
            ui:widget: textarea
```

### Form controls and authentication

The template customizes navigation labels and supplies the signed-in user’s AAP token to the action.

```yaml
presentation:
  buttonLabels:
    createButtonText: Run patching
    reviewButtonText: Review request
    backButtonText: Back
formDecorators:
  - id: ansible.aap-user-token
```

### Launch the AAP job

The action passes selections and variables to the job template. This is an excerpt; see the full YAML for all variables.

```yaml
- id: launchRhelPatchJob
  name: Launch RHEL instance patching
  action: rhaap:launch-job-template
  input:
    token: ${{ secrets.aapToken }}
    values:
      template: RHEL instance patching
      inventory: ${{ parameters.inventory }}
      credentials: ${{ parameters.credentials }}
      limit: ${{ parameters.hostName | default('') }}
      extraVariables:
        patch_scope: ${{ parameters.patchScope }}
```

### Conditional workflow and output

The compliance step runs only when requested. Its result includes optional guidance and a link alongside the AAP job link.

```yaml
- id: showComplianceGuidance
  name: Record requested compliance follow-up
  if: ${{ parameters.showCompliance }}
  action: debug:log
  input:
    message: Compliance follow-up guidance was requested. See the example link in the task output.
```

The output links are defined separately under `output`:

```yaml
links:
  - title: View AAP job
    url: ${{ steps.launchRhelPatchJob.output.data.url }}
  - title: View compliance steps (example)
    if: ${{ parameters.showCompliance }}
    url: https://example.com/patching-compliance
```

The playbook uses repository advisory metadata for security and bug-fix updates. Specific packages can be installed if absent. The approval checkbox records the user’s confirmation; it does not check an external approval system.

## Optional ServiceNow integration

The playbook uses the Red Hat certified `servicenow.itsm` collection to look up a change request before patching and add a work note afterward.

1. Install a compatible version of the certified collection and its dependencies in the AAP execution environment.
2. Create an AAP custom credential that injects `SN_HOST`, `SN_USERNAME`, and `SN_PASSWORD` as environment variables. Mark the password secret. Use an HTTPS instance origin such as `https://your-instance.service-now.com` for `SN_HOST`; attach or select the credential along with the machine credential.
3. Give the ServiceNow account permission to read change requests and update work notes. Ensure the execution environment can reach the instance and trusts its TLS certificate.
4. In the form, select **Update a ServiceNow change ticket?** and enter a ticket such as `CHG0012345` and a nonblank comment.

If the ticket update fails, the job fails even though patching may already have completed. The ServiceNow integration has not been validated against a live instance as part of this example.
