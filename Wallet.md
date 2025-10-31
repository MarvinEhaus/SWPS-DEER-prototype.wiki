
## Overview

The Verifiable Credential Wallet provides a secure and extensible solution for managing digital credentials. 
By default, it comes with support for DEER credentials, but it can easily be extended to handle arbitrary credential types. 
The wallet enables users to create and securely store credentials, while also supporting the generation and verification 
of Verifiable Presentations.

---

## Architecture

As well as the main project, this submodule for the Wallet follows the hexagonal architecture pattern. 
As a Kotlin module, it exposes adapter Classes for usage in other parts of the project.

While the Wallet's domain and use cases are written in Kotlin/common, the SnarkJS Service is platform-specific for Kotlin/JS.

<figure>

```plantuml
@startuml

    component Wallet {
        portin module_interface
        portout ZKP
        portout ORM
        component Domain
        
        together{
            component "Use Cases" as use_case
            component Services
        }
    
        use_case .u.|> module_interface
        Services .u.|> use_case
        Services --> ZKP
        Services --> ORM
        Services -right-> Domain
        use_case ..> Domain
    }
    
    component "SnarkJS Service" as snark
    
    snark .up.|> ZKP
@enduml
```

<figcaption>Figure 1: Simplified visualization of the hexagonal architecture without explicit implementations for ports, use cases and ORM Repositories of the individual classes</figcaption>
</figure>

---

### Outer Layers

This section describes Use Cases, Services and Adapter. 
For a better overview, methods and fields of the classes and interfaces are not listed.
**Note that small auxiliary and domain classes may be missing as well.**
For a more detailed description, please refer to the [code documentation](https://deer.pages.fraunhofer.de/deer-prototype/).

Most of the domain classes are not shown in the diagram.
The UML diagrams for the domain can be found in the next section.

#### Adapter, Port and Service Layers for Credentials

<figure>

```plantuml
@startuml

    skinparam package {
        BackgroundColor White
    }

    package "adapter.in.module" as adapter_in #orange {
        class Wallet <<adapter>>
        'class DependencyProvider 
                    
        'Wallet -r- DependencyProvider: dependencies
    }

    package "port.in" as port_in #yellow {
        package credential as port_in_credential {
            interface DeleteCredentialUseCase <T: Credential> <<port>> 
            interface GetCredentialUseCase <T: Credential> <<port>> 
            interface IssueCredentialUseCase <<port>> 
            interface StoreCredentialUseCase <T: Credential> <<port>> 
            interface VerifyCredentialUseCase <<port>> 
        }
    }

    Wallet -d-> DeleteCredentialUseCase
    Wallet -d-> GetCredentialUseCase
    Wallet -d-> IssueCredentialUseCase
    Wallet -d-> StoreCredentialUseCase
    Wallet -d-> VerifyCredentialUseCase

    package service #green {
        package credential as service_credential {
            together{
                class DeleteCredentialService <T: Credential> 
                class GetCredentialService <T: credential> 
                class IssueCredentialService <T: Credential>
                class StoreCredentialService <T: Credential>
                class VerifyCredentialService <T: Credential> 
            }
        }
    }
    
    DeleteCredentialService .u.|> DeleteCredentialUseCase
    GetCredentialService   .up.|> GetCredentialUseCase
    IssueCredentialService .up.|> IssueCredentialUseCase
    StoreCredentialService .up.|> StoreCredentialUseCase
    VerifyCredentialService .up.|> VerifyCredentialUseCase
    
    package "port.out" as port_out #yellow {
    
        package persistence as port_out_persistence {
            interface GenericCredentialRepository<T: Credential> <<port>> 
        }

        interface ZKPProvider <<port>> 
        interface EDDSASignatureProvider <<port>> 
        
        ZKPProvider .[hidden]l. GenericCredentialRepository
    }    

    package domain {
        class CredentialFactory
    }
    
    DeleteCredentialService o-- GenericCredentialRepository
    GetCredentialService o-- GenericCredentialRepository
    IssueCredentialService o-- EDDSASignatureProvider
    IssueCredentialService o-- CredentialFactory
    StoreCredentialService o-- GenericCredentialRepository
    VerifyCredentialService o-- EDDSASignatureProvider
    VerifyCredentialService o-- ZKPProvider
    
    package "adapter.out" as adapter_out  #orange {
        package persistence as adapter_out_persistence {
            class InMemoryGenericCredentialRepository <T: Credential> <<adapter>> 
        }
         package zkp as adapter_out_zkp {
            class SnarkJsService <<adapter>>
        }
    }
    
    InMemoryGenericCredentialRepository .up.|> GenericCredentialRepository 
    SnarkJsService .up.|> ZKPProvider
    
@enduml
```

<figcaption>Figure 2: Classes and Interfaces of the wallet according to its hexagonal architecture (some arguments are hidden)</figcaption>
</figure>

The figure above shows the classes and interfaces of the Wallet's hexagonal architecture that are related to credentials. 
It shows the three layers of the architecture:
 - the `Adapter` Layer (orange) with adapter classes and the main class of the module (`wallet`)
 - the `Port` Layer (yellow) with defined interfaces (the use cases) 
 - and  the `Service` layer (green) that contains the implementation of the use cases and interacts with the domain classes.

The Layers are sorted from `in` (user interaction with the wallet) to `out` (wallet interaction with the outside world).

#### Adapter, Port and Service Layers for Presentations

Analogous to the UML diagram for Credentials, the following UML diagram shows the classes and interfaces of the Wallet's 
hexagonal architecture that are related to presentations.

```plantuml
@startuml

    skinparam package {
        BackgroundColor White
    }

    package "adapter.in.module" as adapter_in #orange {
        class Wallet <<adapter>>
    }

    package "port.in" as port_in #yellow {
        package presentation as port_in_presentation{
            interface CreatePresentationUseCase <<port>> 
            interface PersistencePresentationUseCase <T: VerifiablePresentation> <<port>> 
            interface VerifyPresentationUseCase <<port>> 
        }
    }

    Wallet -d-> CreatePresentationUseCase
    Wallet -d-> PersistencePresentationUseCase
    Wallet -d-> VerifyPresentationUseCase

    package service #green {
        package credential as service_credential {
            together{
                class CreatePresentationService <T: VerifiablePresentation>
                class PersistencePresentationService <T: VerifiablePresentation>
                class VerifyPresentationService
            }
        }
    }
    
    CreatePresentationService .up.|> CreatePresentationUseCase
    PersistencePresentationService .up.|> PersistencePresentationUseCase
    VerifyPresentationService .up.|> VerifyPresentationUseCase
    
    package "port.out" as port_out #yellow {
    
        package persistence as port_out_persistence {
            interface GenericPresentationRepository<T: VerifiablePresentation> <<port>> 
        }

        interface ZKPProvider <<port>> 
        
    }    
    
    package domain {
        class PresentationFactory
    }

    CreatePresentationService o-- ZKPProvider
    CreatePresentationService o-- PresentationFactory
    PersistencePresentationService o-- GenericPresentationRepository
    VerifyPresentationService o-- ZKPProvider
    
    package "adapter.out" as adapter_out  #orange {
        package persistence as adapter_out_persistence {
            class InMemoryGenericPresentationRepository <T: VerifiablePresentation> <<adapter>> 
        }
         package zkp as adapter_out_zkp {
            class SnarkJsService <<adapter>>
        }
    }
    
    InMemoryGenericPresentationRepository .up.|> GenericPresentationRepository 
    SnarkJsService .up.|> ZKPProvider
    
@enduml

```

Note that, in contrast to the use cases for Credentials, the Delete-, Get- and Store-Use Cases are combined into a single 
interface `PersistencePresentationUseCase`.
This would also be possible for the use cases for Credentials if an according use case is defined.
On the one hand, splitting the use cases into separate interfaces adds more modularity. 
This makes it easier to implement a single specific
use case (e.g., a special implementation for deleting Credentials) without having to copy or reimplement the other methods.
On the other hand, grouping all these methods in one use case reduces the number of interfaces, but for a custom implementation 
of a use case, it is necessary to implement all methods of the interface.

---

### Domain Core

#### Credential-related domain classes

<figure>

```plantuml
@startuml
    package domain {
        package credential {
            abstract Credential {
                + id: UUID
                + issuer: PublicKey
                + holder: PublicKey
                + signature: Signature
                + timestamp: Timestamp
                + root: BigInteger
            
                + {abstract} create(): Credential
                + toJson(): JsonElement
            }
            
            class CredentialFactory {
                + <T: Credential> create()
                + <T: Credential> fromJson()
            }
            
            class PrequalificationCredential {
                + deviceID: BigInteger
                + gridConnectionArea: String
            }
            enum PrequalificationTypes
       
            class ConsentCredential {
                + deviceID: BigInteger
                + hemIssuer: PublicKey
                + hemSignature: Signature
                + flexibilityGive: BigInteger
                + flexibilityReceive: BigInteger
                + tStart: Timestamp
                + tEnd: Timestamp
            }
            
            class DeviceSpecificationsCredential {
                + deviceID: BigInteger
                + deviceName: String
                + deviceOEM: String
                + electronicDescription: String
            }
            
            ConsentCredential .up.|> Credential
            PrequalificationCredential .up.|> Credential
            DeviceSpecificationsCredential .up.|> Credential
        }
        
        
        abstract CreationExtras {
            - map: Map<Qualifier, Any?>
            + {abstract} <T> get(key: KProperty<*>): T?
        }         
        
        class MutableCreationExtras 
        
        package crypto {
            interface Hashable<T,H>
        
            class HashableCreationExtras<H : Hashable<Any?, Any>>
        }
        
        package poseidon {
            class PoseidonHashable<T>
            class PoseidonHash
            
            PoseidonHashable .u.|> Hashable
            Hashable -u-o HashableCreationExtras
            PoseidonHashable --> PoseidonHash
        }
        
        class Qualifier 

        class ModuleJsonBuilder << (S,#FF7700) Singleton >>
        
        MutableCreationExtras .u.|> CreationExtras
        HashableCreationExtras .u.|> CreationExtras
        
        Credential -- HashableCreationExtras : extras 
        CredentialFactory -- HashableCreationExtras

        CreationExtras -- Qualifier
        
        CredentialFactory ..> Credential
        CredentialFactory --> ModuleJsonBuilder
        Credential --> ModuleJsonBuilder
        
        PrequalificationTypes -u- PrequalificationCredential: prequalificationType
        PrequalificationTypes -u- ConsentCredential: consentForUsage
    }
@enduml
```

<figcaption>Figure 3: Credential classes of the Wallet's domain core</figcaption>
</figure>

The UML diagram above shows the classes and interfaces of the Wallet's domain related to credentials.
The Wallet already contains three credential types related to the DEER use case:
 - `PrequalificationCredential`
 - `ConsentCredential`
 - `DeviceSpecificationsCredential`

All Credentials are created by the `CredentialFactory`.
`HashableCreationExtras` are used to ensure at compile time that only data types that can be hashed (to BigInteger)
are used for credentials.
This is necessary to ensure that the credential can be used as circuit input for circom ZKPs.

The serialization of credentials is done by the `ModuleJsonBuilder`. 
The three default credential types are already registered for serialization.
Custom credentials must be registered at the `ModuleJsonBuilder` at runtime inside the `init` block of the `Wallet` class.

#### Presentation-related domain classes

For Verifiable Presentations, there is only one predefined class `AggregatePresentation`.
Analogous to the `CredentialFactory`, the `PresentationFactory` is used to create Verifiable Presentations, while the 
`ModuleJsonBuilder` is used to serialize `VerifiablePresentations`.

To pass additional data to the `PresentationFactory`, the `CreationExtras` class is used.
This is possible since in contrast to Credentials, the properties of Presentations don't have to be hashable. 

The ZKP-related classes, like `CircuitInputs`, `CircomResult` and `Proof` are not shown in the diagram.
Please refer to the code documentation of those classes for more information.

```plantuml
@startuml
    package domain {
        package presentation {
            abstract VerifiablePresentation {
                + publicSignals: List<BigInteger>
                + proof: Proof
                + id: Uuid
            }
            
            class PresentationFactory
            
            class AggregatePresentation 
            
            PresentationFactory ..> VerifiablePresentation
            AggregatePresentation .u.|> VerifiablePresentation
        }
        
        abstract CreationExtras {
            - map: Map<Qualifier, Any?>
            + {abstract} <T> get(key: KProperty<*>): T?
        }         
        
        class ModuleJsonBuilder << (S,#FF7700) Singleton >>
        
        VerifiablePresentation -r-> ModuleJsonBuilder
        PresentationFactory --> ModuleJsonBuilder

        class MutableCreationExtras 
        class Qualifier 
          
        MutableCreationExtras .u.|> CreationExtras
        PresentationFactory -r- CreationExtras
        CreationExtras -- Qualifier
    }            
@enduml
```

---

### Unit Tests for Repositories

Since all repositories should have the same functionality, differing only internally in the database connection and the framework used, the individual test cases are also the same. If implemented correctly, only the test classes differ in the repositories used in the test cases. To avoid code duplication, there is an abstract test class that implements all test cases against a generic repository. Concrete implementations only overwrite the create() method. This allows the same test cases to be used with all implementations.

> <span dir="">\\textcolor{blue}{\\textsf{\\textbf{INFO}}}</span>
>
> This holds for all tests implemented against interfaces. Although details with regard to creation and class fields may differ.

<figure>

```plantuml
@startuml
    abstract AbstractCredentialRepositoryTest {
        - credentialRepository: CredentialRepository
        # createCredentialRepository() : CredentialRepository
        ~ test1()
        ~ test2() ...
    }
    
    class InMemoryCredentialRepositoryTest {
        # createCredentialRepository() : CredentialRepository
    }
    
    InMemoryCredentialRepositoryTest .up.|> AbstractCredentialRepositoryTest
@enduml
```

<figcaption>Figure 4: Pattern for generic test implementation for all repositories of a type</figcaption>
</figure>

---

## Usage

To create an instance of a wallet, the module exposes the `Wallet` class. 
This class serves as an interface to all functionalities that the user may use to manage his wallet.

**Make sure to use always the same instance of `Wallet`.** 
Using multiple instances will result in **undefined behavior**, e.g., when you save a credential with one and try to 
query it with another instance afterward.

---

### Custom Dependency Injection

While the `Wallet` class already binds the default implementations of the use cases it's possible to inject own 
implementations as well. By using the `single()` or `factory()` method inside the `init` lambda the `Wallet` constructor 
takes as optional parameter.

In case the same instance of a service should be used every time, such es for database connections, or it's costly to
create new instances, like the `EDDSASignatureService` or the `SnarkJSService`, one should use `single()` as this 
function will create the injected dependency as a singleton.  
`factory()` on the other hand, will create a new service instance everytime.

In case injected services depend on other injected services use the `get()` method to access already injected services.

Furthermore, custom Credential and Presentation types can be registered at runtime inside the `init` block of the 
`Wallet` class using the `registerCredential()` and `registerPresentation()` methods.
This will add the Serializers of the custom types to the `ModuleJsonBuilder` and make them available for serialization.

Since the NPM packages used for the `EDDSASignatureService` and the `SnarkJSService` are implemented by using builder
functions that return a Promise the initialization of the services is asynchronous.
This is why `Wallet` implements the `invoke` operator and does not make its constructor public.
So `Wallet()` is no constructor call but an asynchronous function call of `invoke()` that returns an instance of the
`Wallet` class.

For more information, e.g., on how to inject dependencies that depend on other dependencies, please see the code 
documentation or the README that gives hands on instructions on how to use the `Wallet` class with custom dependencies.

**Note:**
This interface was implemented because the [Koin Framework](https://insert-koin.io/) cannot handle generic 
dependencies as they are used in this Project. So as a solution a (basic) `DependencyProvider` - inspired from Koin - 
was implemented to take care of Wallet dependencies at runtime.
