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
        verifymethod: Review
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