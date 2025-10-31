The prototype is intended to map the network traffic that will take place later as such.
To achieve this, the clients of agents, aggregators and TSOs are designed as Docker containers that communicate with 
each other via REST APIs (locally on the same device in the prototype).

## Hexagonal Architecture

The prototype should be implemented with a strict hexagonal architecture (the SOLID principle can be neglected for use 
cases and API services) to enable extensions, customizations and the replacement of entire module implementations 
without having to consider dependencies to the domain core or other use cases.

For a basic understanding of what hexagonal architecture is, it is recommended to read into this 
[blog series](https://www.happycoders.eu/de/software-craftsmanship/hexagonale-architektur/).  

To keep the used ORM framework interchangeable, i.e., not to inject dependencies into the domain core through 
ORM specific annotations, separate classes are defined, which are stored by the framework in the DB and mapped to the 
domain classes at the ORM port.

The frontend is designed as a separate web application and receives its own REST API as an interface to the backend.
The REST API for communication between the participants is only used indirectly by the frontend through interaction 
with the backend.

<figure>

```plantuml
@startuml

package Agent {
    component Backend as agent_backend {
        [Domain] as agent_domain
        [Use Cases] as agent_cases
 
        portin "REST-API" as agent_rest
        portin "UI REST-API" as agent_ui_api
        
        portout ZKP as agent_zkp
        portout ORM as agent_orm
        
        agent_cases .> agent_zkp : use
        agent_cases .> agent_domain : use
        agent_cases .> agent_orm : use
        agent_cases -> agent_rest : implements
        agent_cases -> agent_ui_api : implements
    }
    
    note top of agent_ui_api
      Separate APIS for communication and 
      local endpoints of the web application
    end note
        
    [Frontend] as agent_ui
    node Wallet as agent_wallet
    [ORM Framework] as agent_orm_framework
    [ORM Classes] as agent_orm_domain
    
    database DB as agent_db
    database NoSQL as agent_db2
    
    note bottom of agent_db2
        Depending on the usecase
        different types of DBs 
        may be used to mach the
        read/write ratio
    end note
    
    agent_ui .> agent_rest : use
    agent_ui -- agent_ui_api
    agent_wallet -up-> agent_zkp: implements
    agent_orm <-- agent_orm_framework : implements
    agent_orm_domain ..> agent_domain : mirrors 
    agent_orm_framework .> agent_orm_domain : use
    agent_orm_framework -- agent_db
    agent_orm_framework -- agent_db2
}

package Aggregator {
    component Backend as agg_backend {
        [Domain] as agg_domain
        [Use Cases] as agg_cases
        
        portin "REST-API" as agg_rest
        portin "UI REST-API" as agg_ui_api
        
        portout ORM as agg_orm
        portout ZKP as agg_zkp
        
        agg_domain <. agg_cases : use
        agg_cases .> agg_zkp : use
        agg_cases .> agg_orm : use
        agg_cases -> agg_rest : implements
        agg_cases -> agg_ui_api : implements
    }
    
    [Frontend] as agg_ui
    node Wallet as agg_zkp_service
    [ORM Classes] as agg_orm_domain
    [ORM Framework] as agg_orm_framework
    
    database DB as agg_db
    database NoSQL as agg_db2
    
    note bottom of agg_zkp_service
        Submodule implementation of a 
        generic wallet capable of 
        handling all credentials / proofs
    end note

    agg_ui ..> agg_rest : use
    agg_ui -- agg_ui_api
    agg_orm <--- agg_orm_framework : implements
    agg_orm_framework -- agg_db
    agg_orm_framework -- agg_db2
    agg_orm_domain ..> agg_domain : mirrors 
    agg_orm_framework ..> agg_orm_domain : use
    agg_zkp <-- agg_zkp_service : implements
}

package TSO {
    component Backend as tso_backend {
        [Domain] as tso_domain
        [Use Cases] as tso_cases
        
        portin "UI REST-API" as tso_ui_api
        portin "REST-API" as tso_rest
        
        portout ZKP as tso_zkp
        portout ORM as tso_orm
        
        tso_domain <. tso_cases : use
        tso_cases .> tso_zkp : use
        tso_cases .> tso_orm : use
        tso_cases -> tso_rest : implements
        tso_cases -> tso_ui_api : implements
    }
    
    [Frontend] as tso_ui
    node Wallet as tso_zkp_service
    [ORM Classes] as tso_orm_domain
    [ORM Framework] as tso_orm_framework
    
    database DB as tso_db
    database NoSQL as tso_db2
    
    tso_ui ..> tso_rest : use
    tso_ui -- tso_ui_api
    
    tso_zkp <-- tso_zkp_service : implements
    tso_orm <-- tso_orm_framework : implements
    tso_orm_domain ..> tso_domain : mirrors 
    tso_orm_framework ..> tso_orm_domain : use
    tso_orm_framework -- tso_db
    tso_orm_framework -- tso_db2
    
}

agent_rest <-right-> agg_rest : communication
agg_rest -right- tso_rest : communication

@enduml
```

  <figcaption>
    Figure 1: Simplified visualization of the hexagonal architecture without explicit implementations for ports, use cases and Repositories of the individual classes
  </figcaption>
</figure>

## Chosen Language

When selecting the language, the existing zkSNARK libraries were the main deciding factor.
There are implementations for Rust (ark-circom - which was also used in Heimdall) and for JS/TS (jsSnarks).
No comparable libraries were found for the Java world.
Developing a custom library for Kotlin/Java is definitely out of scope for this project.
Wrapping ark-circom in an interoperable C library for integration in Kotlin is also too complex (both wrapping as such 
and subsequent use).

However, if it is possible to implement a ZKP service as a separate **local** docker container, this container could be
written in Rust and integrated into the Kotlin backend via a minimal API.
This is worth considering because Kotlin allows us to use very established Java frameworks such as Hibernate, 
while Rust only has an SQL query builder in the form of Diesel, which makes it difficult to implement a clean ORM pattern.

Another option would be to inline the zkSNARK libraries for JS in Kotlin/JS code. This will restrict the Prototype
to a NodeJS application, but since it's only a prototype, this shouldn't be a big deal. 

To avoid this restriction, native processes (created with the ProcessBuilder of Java) and the cli of the compiled 
outputs of Circom circuits (snarkJS as well as C++) may be used.

| Language      |   REST-Framework   |   ORM-Framework    |    zkSNARK Lib     |     type safe      | Notes                                                                                           |
|---------------|:------------------:|:------------------:|:------------------:|:------------------:|-------------------------------------------------------------------------------------------------|
| JS/TS         | :white_check_mark: | :white_check_mark: | :white_check_mark: |        :x:         | :white_check_mark: easy to read                                                                 |
| Rust          | :white_check_mark: |        :x:         | :white_check_mark: | :white_check_mark: | :white_check_mark: Heimdall is implemented in Rust <br> :x: complex memory ownership            |
| Kotlin (Java) | :white_check_mark: | :white_check_mark: |        :x:         | :white_check_mark: | :white_check_mark: simpler to read and to develop as Rust                                       |
| Kotlin/JS     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | it is not possible to estimate if the ORM Framework "exposed" is really compatible to Kotlin/JS | 

**Considering the listed language above, the decision was made to use Kotlin for the main part of the Backend.**
Maybe later the Frontend may also be implemented in Kotlin using the Compose Framework.
**ZKP related parts of the Backend will be implemented in Kotlin/JS using snarkJS** as a separate Kotlin-Module.

In a previous proposal ZKP related parts of the Backend were suggested to be implemented in Rust and hosted in a local 
docker container as described above. However, this was discarded due to the considerable development time with rust.
