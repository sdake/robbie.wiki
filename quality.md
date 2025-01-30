# Properties of software quality

```mermaid
graph TD
    A[Software Quality Characteristics - ISO/IEC 25010]
    A --> B(Functional Suitability)
    A --> C(Performance Efficiency)
    A --> D(Compatibility)
    A --> E(Usability)
    A --> F(Reliability)
    A --> G(Security)
    A --> H(Maintainability)
    A --> I(Portability)

    B --> B1(Functional Completeness)
    B --> B2(Functional Correctness)
    B --> B3(Functional Appropriateness)

    C --> C1(Time Behaviour)
    C --> C2(Resource Utilization)
    C --> C3(Capacity)

    D --> D1(Co-existence)
    D --> D2(Interoperability)

    E --> E1(Appropriateness Recognizability)
    E --> E2(Learnability)
    E --> E3(Operability)
    E --> E4(User Error Protection)
    E --> E5(User Interface Aesthetics)
    E --> E6(Accessibility)

    F --> F1(Maturity)
    F --> F2(Availability)
    F --> F3(Fault Tolerance)
    F --> F4(Recoverability)

    G --> G1(Confidentiality)
    G --> G2(Integrity)
    G --> G3(Non-repudiation)
    G --> G4(Accountability)
    G --> G5(Authenticity)

    H --> H1(Modularity)
    H --> H2(Reusability)
    H --> H3(Analysability)
    H --> H4(Modifiability)
    H --> H5(Testability)

    I --> I1(Adaptability)
    I --> I2(Installability)
    I --> I3(Replaceability)

    subgraph "Functional Suitability"
    B1(Functional Completeness<br>- Extent to which functions<br>cover all tasks and objectives)
    B2(Functional Correctness<br>- Correct results with<br>needed precision)
    B3(Functional Appropriateness<br>- Functions facilitate<br>task accomplishment)
    end

    subgraph "Performance Efficiency"
    C1(Time Behaviour<br>- Response/processing times<br>and throughput rates)
    C2(Resource Utilization<br>- Amounts and types of<br>resources used)
    C3(Capacity<br>- Maximum parameter limits)
    end

    subgraph "Compatibility"
    D1(Co-existence<br>- Functions efficiently in shared<br>environment without impacting others)
    D2(Interoperability<br>- Ability to exchange and use<br>information with other systems)
    end

    subgraph "Usability"
    E1(Appropriateness Recognizability<br>- Users can recognize if<br>appropriate for their needs)
    E2(Learnability<br>- Ease of learning to use)
    E3(Operability<br>- Ease of operation and control)
    E4(User Error Protection<br>- System protects users<br>against errors)
    E5(User Interface Aesthetics<br>- Pleasing and satisfying UI)
    E6(Accessibility<br>- Usable by people with widest<br>range of characteristics)
    end

    subgraph "Reliability"
    F1(Maturity<br>- Meets needs for reliability<br>under normal operation)
    F2(Availability<br>- Operational and accessible<br>when required)
    F3(Fault Tolerance<br>- Operates as intended despite<br>hardware/software faults)
    F4(Recoverability<br>- Recovers data and re-establishes<br>state after interruption/failure)
    end

    subgraph "Security"
    G1(Confidentiality<br>- Data accessible only to<br>authorized users)
    G2(Integrity<br>- Prevents unauthorized access to<br>or modification of data/programs)
    G3(Non-repudiation<br>- Actions can be proven to<br>have taken place)
    G4(Accountability<br>- Actions can be traced<br>uniquely to an entity)
    G5(Authenticity<br>- Identity of subject/resource<br>can be proven)
    end

    subgraph "Maintainability"
    H1(Modularity<br>- Change to one component has<br>minimal impact on others)
    H2(Reusability<br>- Asset can be used in more<br>than one system)
    H3(Analysability<br>- Easy to assess impact of change,<br>diagnose deficiencies, identify parts to modify)
    H4(Modifiability<br>- Can be modified without<br>introducing defects)
    H5(Testability<br>- Easy to establish test criteria<br>and perform tests)
    end

    subgraph "Portability"
    I1(Adaptability<br>- Can be adapted for different<br>hardware/software environments)
    I2(Installability<br>- Can be successfully installed/uninstalled)
    I3(Replaceability<br>- Can replace another product for<br>same purpose in same environment)
    end
```
