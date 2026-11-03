sks
===

Big Data Know How

Please find my blog on Big Data Knowhow at http://bigdataknowhow.weebly.com

## Repository structure

| Path | Contents |
| --- | --- |
| [pipeline](pipeline/), [dataflow](dataflow/) | Root-level pipelines and mapping data flows |
| [dataset](dataset/), [linkedService](linkedService/) | Data and connection definitions |
| [factory](factory/), [integrationRuntime](integrationRuntime/) | Factory and runtime configuration |
| [credential](credential/), [managedVirtualNetwork](managedVirtualNetwork/) | Azure identity and network resource definitions |
| [notebook](notebook/) | Synapse notebook definitions |
| [adfjems](adfjems/) | Separate collection of Data Factory demos and templates |
| [azure-pipelines.yml](azure-pipelines.yml) | Starter Azure DevOps pipeline |
| [publish_config.json](publish_config.json) | Publishing configuration |

Keep the Azure resource folders and publishing configuration in place for Git
integration. The `adfjems` collection is intentionally separate from the
root-level resources.
