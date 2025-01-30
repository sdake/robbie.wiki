# Properties of software quality

```mermaid
mindmap
  root((ISO/IEC 25010<br>Software Quality))
    Functional Suitability
      Functional Completeness
      Functional Correctness
      Functional Appropriateness
    Performance Efficiency
      Time Behaviour
      Resource Utilization
      Capacity
    Compatibility
      Co-existence
      Interoperability
    Usability
      Appropriateness Recognizability
      Learnability
      Operability
      User Error Protection
      User Interface Aesthetics
      Accessibility
    Reliability
      Maturity
      Availability
      Fault Tolerance
      Recoverability
    Security
      Confidentiality
      Integrity
      Non-repudiation
      Accountability
      Authenticity
    Maintainability
      Modularity
      Reusability
      Analysability
      Modifiability
      Testability
    Portability
      Adaptability
      Installability
      Replaceability
```

# Detailed properties of software quality:

```mermaid
mindmap
  root((ISO/IEC 25010<br>Software Quality))
    Functional Suitability
      Functional Completeness - Extent to which functions<br>cover all tasks and objectives
      Functional Correctness - Correct results with<br>needed precision
      Functional Appropriateness<br>- Functions facilitate<br>task accomplishment
    Performance Efficiency
      Time Behaviour<br>- Response/processing times<br>and throughput rates
      Resource Utilization<br>- Amounts and types of<br>resources used
      Capacity<br>- Maximum parameter limits
    Compatibility
      Co-existence<br>- Functions efficiently in shared<br>environment without impacting others
      Interoperability<br>- Ability to exchange and use<br>information with other systems
    Usability
      Appropriateness Recognizability<br>- Users can recognize if<br>appropriate for their needs
      Learnability<br>- Ease of learning to use
      Operability<br>- Ease of operation and control
      User Error Protection<br>- System protects users<br>against errors
      User Interface Aesthetics<br>- Pleasing and satisfying UI
      Accessibility<br>- Usable by people with widest<br>range of characteristics
    Reliability
      Maturity<br>- Meets needs for reliability<br>under normal operation
      Availability<br>- Operational and accessible<br>when required
      Fault Tolerance<br>- Operates as intended despite<br>hardware/software faults
      Recoverability<br>- Recovers data and re-establishes<br>state after interruption/failure
    Security
      Confidentiality<br>- Data accessible only to<br>authorized users
      Integrity<br>- Prevents unauthorized access to<br>or modification of data/programs
      Non-repudiation<br>- Actions can be proven to<br>have taken place
      Accountability<br>- Actions can be traced<br>uniquely to an entity
      Authenticity<br>- Identity of subject/resource<br>can be proven
    Maintainability
      Modularity<br>- Change to one component has<br>minimal impact on others
      Reusability<br>- Asset can be used in more<br>than one system
      Analysability<br>- Easy to assess impact of change,<br>diagnose deficiencies, identify parts to modify
      Modifiability<br>- Can be modified without<br>introducing defects
      Testability<br>- Easy to establish test criteria<br>and perform tests
    Portability
      Adaptability<br>- Can be adapted for different<br>hardware/software environments
      Installability<br>- Can be successfully installed/uninstalled
      Replaceability<br>- Can replace another product for<br>same purpose in same environment
```

# Linked ISO 25010

```mermaid
mindmap
  root((ISO/IEC 25010<br>Software Quality))
    Functional Suitability
      ::link(#functional-suitability)
      Functional Completeness
        ::link(#functional-completeness)
      Functional Correctness
        ::link(#functional-correctness)
      Functional Appropriateness
        ::link(#functional-appropriateness)
    Performance Efficiency
      ::link(#performance-efficiency)
      Time Behaviour
        ::link(#time-behaviour)
      Resource Utilization
        ::link(#resource-utilization)
      Capacity
        ::link(#capacity)
    Compatibility
      ::link(#compatibility)
      Co-existence
        ::link(#co-existence)
      Interoperability
        ::link(#interoperability)
    Usability
      ::link(#usability)
      Appropriateness Recognizability
        ::link(#appropriateness-recognizability)
      Learnability
        ::link(#learnability)
      Operability
        ::link(#operability)
      User Error Protection
        ::link(#user-error-protection)
      User Interface Aesthetics
        ::link(#user-interface-aesthetics)
      Accessibility
        ::link(#accessibility)
    Reliability
      ::link(#reliability)
      Maturity
        ::link(#maturity)
      Availability
        ::link(#availability)
      Fault Tolerance
        ::link(#fault-tolerance)
      Recoverability
        ::link(#recoverability)
    Security
      ::link(#security)
      Confidentiality
        ::link(#confidentiality)
      Integrity
        ::link(#integrity)
      Non-repudiation
        ::link(#non-repudiation)
      Accountability
        ::link(#accountability)
      Authenticity
        ::link(#authenticity)
    Maintainability
      ::link(#maintainability)
      Modularity
        ::link(#modularity)
      Reusability
        ::link(#reusability)
      Analysability
        ::link(#analysability)
      Modifiability
        ::link(#modifiability)
      Testability
        ::link(#testability)
    Portability
      ::link(#portability)
      Adaptability
        ::link(#adaptability)
      Installability
        ::link(#installability)
      Replaceability
        ::link(#replaceability)
```

Quadrant chart:

```mermaid
quadrantChart
      title ISO/IEC 25010 - Quality Characteristics
      x-axis "Low Importance" --> "High Importance"
      y-axis "Difficult to Measure" --> "Easy to Measure"
      quadrant-1 Functional Suitability, Performance Efficiency
      quadrant-2 Security, Reliability
      quadrant-3 Usability, Portability
      quadrant-4 Maintainability, Compatibility
```

Pie chart:

```mermaid
pie title "ISO/IEC 25010 - Main Quality Characteristics"
    "Functional Suitability" : 8
    "Performance Efficiency" : 7
    "Compatibility" : 6
    "Usability" : 9
    "Reliability" : 8
    "Security" : 9
    "Maintainability" : 7
    "Portability" : 6
```

Requirements diagram:

```mermaid
requirementDiagram

    requirement iso25010 {
        id: 1
        text: ISO/IEC 25010 Software Quality Characteristics.
        risk: Medium

    }

    element FunctionalSuitability {
        type: Quality Characteristic
        docref: "Section 4.1"
    }
    element PerformanceEfficiency {
        type: Quality Characteristic
        docref: "Section 4.2"
    }

    iso25010 - Satisfies -> FunctionalSuitability
    iso25010 - Satisfies -> PerformanceEfficiency
```

Advanced approach:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '18px', 'fontFamily': 'arial'}}}%%
graph TD
    A[ISO/IEC 25010<br>Software Quality]

    subgraph "Functional Suitability"
        A --> B(Functional Completeness)
        A --> C(Functional Correctness)
        A --> D(Functional Appropriateness)
    end

    subgraph "Performance Efficiency"
        A --> E(Time Behaviour)
        A --> F(Resource Utilization)
        A --> G(Capacity)
    end

    subgraph "Compatibility"
        A --> H(Co-existence)
        A --> I(Interoperability)
    end

    subgraph "Usability"
        A --> J(Appropriateness<br>Recognizability)
        A --> K(Learnability)
        A --> L(Operability)
        A --> M(User Error Protection)
        A --> N(User Interface<br>Aesthetics)
        A --> O(Accessibility)
    end

    subgraph "Reliability"
        A --> P(Maturity)
        A --> Q(Availability)
        A --> R(Fault Tolerance)
        A --> S(Recoverability)
    end

    subgraph "Security"
        A --> T(Confidentiality)
        A --> U(Integrity)
        A --> V(Non-repudiation)
        A --> W(Accountability)
        A --> X(Authenticity)
    end

    subgraph "Maintainability"
        A --> Y(Modularity)
        A --> Z(Reusability)
        A --> AA(Analysability)
        A --> AB(Modifiability)
        A --> AC(Testability)
    end

    subgraph "Portability"
        A --> AD(Adaptability)
        A --> AE(Installability)
        A --> AF(Replaceability)
    end

    style A fill:#0000FF,color:#FFFFFF
    style B fill:#FFFF00
    style C fill:#FFFF00
    style D fill:#FFFF00
    style E fill:#ccffcc
    style F fill:#ccffcc
    style G fill:#ccffcc
    style H fill:#FFFF00
    style I fill:#FFFF00
    style J fill:#cc99ff
    style K fill:#cc99ff
    style L fill:#cc99ff
    style M fill:#cc99ff
    style N fill:#cc99ff
    style O fill:#cc99ff
    style P fill:#ff9999
    style Q fill:#ff9999
    style R fill:#ff9999
    style S fill:#ff9999
    style T fill:#ff9966
    style U fill:#ff9966
    style V fill:#ff9966
    style W fill:#ff9966
    style X fill:#ff9966
    style Y fill:#ffcc99
    style Z fill:#ffcc99
    style AA fill:#ffcc99
    style AB fill:#ffcc99
    style AC fill:#ffcc99
    style AD fill:#6699ff
    style AE fill:#6699ff
    style AF fill:#6699ff
```

Advanced approach without formatting:

```mermaid
graph TD
    A[ISO/IEC 25010<br>Software Quality]

    subgraph "Functional Suitability"
        A --> B(Functional<br>Completeness)
        A --> C(Functional<br>Correctness)
        A --> D(Functional<br>Appropriateness)
    end

    subgraph "Performance Efficiency"
        A --> E(Time Behaviour)
        A --> F(Resource<br>Utilization)
        A --> G(Capacity)
    end

    subgraph "Compatibility"
        A --> H(Co-existence)
        A --> I(Interoperability)
    end

    subgraph "Usability"
        A --> J(Appropriateness<br>Recognizability)
        A --> K(Learnability)
        A --> L(Operability)
        A --> M(User Error<br>Protection)
        A --> N(User Interface<br>Aesthetics)
        A --> O(Accessibility)
    end

    subgraph "Reliability"
        A --> P(Maturity)
        A --> Q(Availability)
        A --> R(Fault Tolerance)
        A --> S(Recoverability)
    end

    subgraph "Security"
        A --> T(Confidentiality)
        A --> U(Integrity)
        A --> V(Non-repudiation)
        A --> W(Accountability)
        A --> X(Authenticity)
    end

    subgraph "Maintainability"
        A --> Y(Modularity)
        A --> Z(Reusability)
        A --> AA(Analysability)
        A --> AB(Modifiability)
        A --> AC(Testability)
    end

    subgraph "Portability"
        A --> AD(Adaptability)
        A --> AE(Installability)
        A --> AF(Replaceability)
    end
```

TD:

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

# Flowchart

```mermaid
graph TD
    A[Software product quality<br>(ISO/IEC 25000)]
    A --> B(Functionality<br>suitability)
    A --> C(Performance<br>efficiency)
    A --> D(Compatibility)
    A --> E(Usability)
    A --> F(Reliability)
    A --> G(Security)
    A --> H(Maintainability)
    A --> I(Portability)

    B --> B1(Functional<br>completeness)
    B --> B2(Functional<br>correctness)
    B --> B3(Functional<br>appropriateness)

    C --> C1(Time behavior)
    C --> C2(Resource<br>utilization)
    C --> C3(Capacity)

    D --> D1(Co-existence)
    D --> D2(Interoperability)

    E --> E1(Appropriateness<br>recognisability)
    E --> E2(Learnability)
    E --> E3(Operability)
    E --> E4(User interface<br>aesthetics)
    E --> E5(Accessibility)

    F --> F1(Maturity)
    F --> F2(Availability)
    F --> F3(Fault tolerance)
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
```

# ISO 25010 Software Quality Model Details

## Functional Suitability

**Definition:** Degree to which a product or system provides functions that meet stated and implied needs when used under specified conditions.

*   **Functional Completeness:** Degree to which the set of functions covers all the specified tasks and user objectives.
*   **Functional Correctness:** Degree to which a product or system provides the correct results with the needed degree of precision.
*   **Functional Appropriateness:** Degree to which the functions facilitate the accomplishment of specified tasks and objectives.

## Performance Efficiency

**Definition:** Performance relative to the amount of resources used under stated conditions.

*   **Time Behaviour:** Degree to which the response and processing times and throughput rates of a product or system, when performing its functions, meet requirements.
*   **Resource Utilization:** Degree to which the amounts and types of resources used by a product or system, when performing its functions, meet requirements.
*   **Capacity:** Degree to which the maximum limits of a product or system parameter meet requirements.

## Compatibility

**Definition:** Degree to which a product, system, or component can exchange information with other products, systems, or components, and/or perform its required functions, while sharing the same hardware or software environment.

*   **Co-existence:** Degree to which a product can perform its required functions efficiently while sharing a common environment and resources with other products, without detrimental impact on any other product.
*   **Interoperability:** Degree to which two or more systems, products, or components can exchange information and use the information that has been exchanged.

## Usability

**Definition:** Degree to which a product or system can be used by specified users to achieve specified goals with effectiveness, efficiency, and satisfaction in a specified context of use.

*   **Appropriateness Recognizability:** Degree to which users can recognize whether a product or system is appropriate for their needs.
*   **Learnability:** Degree to which a product or system can be used by specified users to achieve specified goals of learning to use the product or system with effectiveness, efficiency, freedom from risk, and satisfaction in a specified context of use.
*   **Operability:** Degree to which a product or system has attributes that make it easy to operate and control.
*   **User Error Protection:** Degree to which a system protects users against making errors.
*   **User Interface Aesthetics:** Degree to which a user interface enables pleasing and satisfying interaction for the user.
*   **Accessibility:** Degree to which a product or system can be used by people with the widest range of characteristics and capabilities to achieve a specified goal in a specified context of use.

## Reliability

**Definition:** Degree to which a system, product, or component performs specified functions under specified conditions for a specified period of time.

*   **Maturity:** Degree to which a system, product, or component meets needs for reliability under normal operation.
*   **Availability:** Degree to which a system, product, or component is operational and accessible when required for use.
*   **Fault Tolerance:** Degree to which a system, product, or component operates as intended despite the presence of hardware or software faults.
*   **Recoverability:** Degree to which, in the event of an interruption or a failure, a product or system can recover the data directly affected and re-establish the desired state of the system.

## Security

**Definition:** Degree to which a product or system protects information and data so that persons or other products or systems have the degree of data access appropriate to their types and levels of authorization.

*   **Confidentiality:** Degree to which a product or system ensures that data are accessible only to those authorized to have access.
*   **Integrity:** Degree to which a system, product, or component prevents unauthorized access to, or modification of, computer programs or data.
*   **Non-repudiation:** Degree to which actions or events can be proven to have taken place, so that the events or actions cannot be repudiated later.
*   **Accountability:** Degree to which the actions of an entity can be traced uniquely to the entity.
*   **Authenticity:** Degree to which the identity of a subject or resource can be proved to be the one claimed.

## Maintainability

**Definition:** Degree of effectiveness and efficiency with which a product or system can be modified by the intended maintainers.

*   **Modularity:** Degree to which a system or computer program is composed of discrete components such that a change to one component has minimal impact on other components.
*   **Reusability:** Degree to which an asset can be used in more than one system, or in building other assets.
*   **Analysability:** Degree of effectiveness and efficiency with which it is possible to assess the impact on a product or system of an intended change to one or more of its parts, or to diagnose a product for deficiencies or causes of failures, or to identify parts to be modified.
*   **Modifiability:** Degree to which a product or system can be effectively and efficiently modified without introducing defects or degrading existing product quality.
*   **Testability:** Degree of effectiveness and efficiency with which test criteria can be established for a system, product, or component and tests can be performed to determine whether those criteria have been met.

## Portability

**Definition:** Degree of effectiveness and efficiency with which a system, product, or component can be transferred from one hardware, software, or other operational or usage environment to another.

*   **Adaptability:** Degree to which a product or system can effectively and efficiently be adapted for different or evolving hardware, software, or other operational or usage environments.
*   **Installability:** Degree of effectiveness and efficiency with which a product or system can be successfully installed and/or uninstalled in a specified environment.
*   **Replaceability:** Degree to which a product can replace another specified software product for the same purpose in the same environment.