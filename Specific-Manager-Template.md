FSMs/SSMs are Service Platform's external plugins implemented by developers that are managed by a particular Service Platform's plugin, called Specific Manager Registry (SMR). SMR is responsible for managing the lifecycle of FSMs/SSMs including onboarding, instantiation, updating, and termination. To provide a sophisticated management, SMR requires collecting a couple of metadata from FSMs/SSMs which should be provided by the FSM/SSM developers. These metadata are then used to register FSMs/SSMs into the Service Platform. Furthermore, to avoid SSM/FSM name collision, developers should provide unique names for their FSMs/SSMs. To this end, the specific manager template helps developers to provide the required metadata and unique names for their FSMs/SSMs. The two main functionalities carry out by the template are as follows:

### Registration:

The registration procedure consists of two steps including collecting the metadata during the FSM/SSM implementation and forwarding them to the SMR during the FSM/SSM instantiation. The following table includes the required metadata and a short explanation of them.

| Metadata        | Description         | Required for |Provided by|
| ----------------|---------------------| -------------|-----------|
| specific_manager_type| the FSM/SSM type which could be either fsm or ssm. | FSMs/SSMs | Developer |
| service_name      | the name of the service that the FSM/SSM belongs to      |   FSMs/SSMs | Developer |
| function_name | the name of the VNF that the fsm belongs to      |    FSMs | Developer |
| specific_manager_name      | the actual fsm/ssm name (e.g., placement, scaling) | FSMs/SSMs | Developer |
| id_number    | an id number to differentiate FSMs/SSMs developed for the same purpose|   FSMs/SSMs | Developer |
| version | version of the FSM/SSM|    FSMs/SSMs | Developer |
| description      | the FSM/SSM description	FSMs/SSMs | FSMs/SSMs | Developer |
| uuid      | the FSM/SSM unique identifier      |   FSMs/SSMs | SMR |
| sfuuid | the unique identifier of service/VNF that the FSM/SSM belongs to|FSMs/SSMs|FLM/SLM|
| update_version | needs the be populated by true if the FSM/SSM is an updated version of existing FSM/SSM|FSMs/SSMs | Developer |

The actual registration process happens during the FSM/SSM instantiations. Once the FSM/SSM container is started, the template comes into play and sends all the metadata provided by the developers to the SMR through the message broker. The SMR receives the metadata, generates a unique identifier for FSM/SSM and store a record of it. If no error happens during the registration, SMR sends a Registration_OK response to the FSM/SSM template and the template, then, triggers the actual function of the FSM/SSM. The registration workflow is depicted in the following figure.

![SSM/FSM registration workflow](https://github.com/sonata-nfv/son-sm/wiki/images/registration.png)
### Naming Pattern:

The Template also provides a naming pattern that helps developers to provide meaningful and unique names for FSMs/SSMs in order to avoid name collision in the Service Platform. The pattern contains multiple metadata that is combined to create the FSM/SSM unique names.

The SSM and FSM names are a combination of the following items, respectively:

##### SSM name:

* son, `[specific_manger_type]`, `[service_name]`, `[specific_manager_name]`, `[id_number]`

##### FSM name:

* son, `[specific_manger_type]`, `[service_name]`, `[function_name]`, `[specific_manager_name]`, `[id_number]`

Note that, the name provided by the template should be included in the NSD/VNFD as the FSM/SSM id. The following example shows how FSM names are embedded into a VNFD.

```
function_specific_managers:
  - id: "sonfsmservice1firewallplacement1"
    description: "placement FSM for firrewall"
    image: "hadik3r/sonfsmservice1firewallplacement1"

  - id: "sonfsmservice1firewallscaling1"
    description: "scaling FSM for firrewall"
    image: "hadik3r/sonfsmservice1firewallscaling1"
```