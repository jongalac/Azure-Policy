# Azure Policy tagging examples

Five custom Azure Policy definitions enforce a baseline tagging convention. Category and patch-group tags can help downstream tooling classify VMs for a patch schedule.

| Definition | Scope of rule | Checks |
| --- | --- | --- |
| [require-category-vm](require-category-vm) | Azure virtual machines | The configured tag value must be in the assigned array. Permitted array entries are `CAT1`, `CAT2` and `CAT3`. |
| [require-patch-group-vm](require-patch-group-vm) | Azure virtual machines | The configured tag value must be in the assigned array. Permitted array entries are `PG1` and `PG2`. |
| [require-costcentre-all-resources](require-costcentre-all-resources) | Resources evaluated in Indexed mode | The configured cost-centre tag must exist. |
| [require-environment-all-resources](require-environment-all-resources) | Resources evaluated in Indexed mode | The configured environment tag must exist. |
| [require-owner-all-resources](require-owner-all-resources) | Resources evaluated in Indexed mode | The configured owner tag must exist. |

The extensionless files contain JSON policy definitions. Each definition has a `tagName` parameter. Assign the VM definitions with a `tagValue` array as well. The three presence-only definitions check for the tag key. All five use the `deny` effect, so test assignments on a small scope and check the expected create and update behaviour before applying them more widely. Patch scheduling requires a separate service or workflow.
