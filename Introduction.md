This repository contains the tools that we provided to support developers for creating Functions-Specific Managers (FSMs) and Service-Specific Managers (SSMs). FSMs and SSMs are container-based programmes, implemented by network service developers, aiming at improving the programmability of the lifecycle management of Virtualized Network Functions (VNFs) and Network Services (NSs), respectively. Typical examples for such specific managers are custom service scaling and placement algorithms which place VNFs near to the users and automatically adapt the deployment to the current workload. Using these managers, the SONATA platform offers a novel level of flexibility to network function/service developers by adding programmability directly to the management and orchestration system. The following figure shows parts of SONATA MANO framework which interact with FSMs/SSMs component.

![FSMs/SSMs position in MANO framework](https://github.com/sonata-nfv/son-sm/wiki/images/SSM&SMR.png)

FSM/SSM supporting tools and examples include the following: 

2. [[Template|https://github.com/sonata-nfv/son-sm/wiki/Specific-Manager-Template]]
3. [[Configuration example|https://github.com/sonata-nfv/son-sm/wiki/Configuration-FSM]]
4. [[Placement example|https://github.com/sonata-nfv/son-sm/wiki/Placement-SSM]]
5. [[Monitoring example|https://github.com/sonata-nfv/son-sm/wiki/Monitoring-SSM]]
6. [[Dumb FSM and SSM examples|https://github.com/sonata-nfv/son-sm/wiki/Dumb-FSM-and-SSM]]

More details about SSMs and FSMs are available on the following link:

* [SONATA: Service Programming and Orchestration for Virtualized Software Networks](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7962785)
