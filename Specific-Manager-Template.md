FSMs/SSMs are Service Platform's external plugins implemented by developers that are managed by a particular Service Platform's plugin, called Specific Manager Registry (SMR). SMR is responsible for managing the lifecycle of FSMs/SSMs including onboarding, instantiation, updating, and termination. To provide a sophisticated management, SMR requires collecting a couple of metadata from FSMs/SSMs which should be provided by the FSM/SSM developers. These metadata are then used to register FSMs/SSMs into the Service Platform. Furthermore, to avoid SSM/FSM name collision, developers should provide unique names for their FSMs/SSMs. To this end, the specific manager template helps developers to provide the required metadata and unique names for their FSMs/SSMs. The two main functionalities carry out by the template are as follows:

## Registration:

The registration procedure consists of two steps including collecting the metadata during the FSM/SSM implementation and forwarding them to the SMR during the FSM/SSM instantiation. The following table includes the required metadata and a short explanation of them.

| Metadata        | Description           | Required for  |Provided by|
| ----------------|:---------------------:| -------------:|-----------|
| specific_manager_type      | the FSM/SSM type which could be either fsm or ssm. | FSMs/SSMs | Developer |
| service_name      | the name of the service that the FSM/SSM belongs to      |   FSMs/SSMs | Developer |
| function_name | the name of the VNF that the fsm belongs to      |    FSMs/SSMs | Developer |
| specific_manager_name      | the actual fsm/ssm name (e.g., placement, scaling) | FSMs/SSMs | Developer |
| id_number    | an id number to differentiate FSMs/SSMs developed for the same purpose|   FSMs/SSMs | Developer |
| version | version of the FSM/SSM|    FSMs/SSMs | Developer |
| description      | the FSM/SSM description	FSMs/SSMs | FSMs/SSMs | Developer |
| uuid      | the FSM/SSM unique identifier      |   FSMs/SSMs | SMR |
| sfuuid | the unique identifier of service/VNF that the FSM/SSM belongs to|    FSMs/SSMs | FLM/SLM |
| update_version | needs the be populated by true if the FSM/SSM is an updated version of existing FSM/SSM|    FSMs/SSMs | Developer |

## Naming Pattern: