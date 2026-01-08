# Ralph Wiggum Pattern: Mermaid Diagrams

## 1. Traditional vs Ralph Wiggum Workflow Comparison

This sequence diagram contrasts the traditional single-shot approach with the Ralph Wiggum iterative loop.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent (Claude Code)
    participant E as Evaluator
    
    rect rgb(255, 230, 230)
    Note over U,E: Traditional Approach (2025)
    U->>A: Send prompt
    A->>A: Process task
    A->>U: "I'm done!" ✓
    U->>E: Run evaluation
    E->>U: ❌ Actually incomplete
    U->>U: Manually fix or re-prompt
    end
    
    rect rgb(230, 255, 230)
    Note over U,E: Ralph Wiggum Approach (2026)
    U->>A: Send prompt + success criteria
    loop Until truly complete
        A->>A: Process task
        A->>E: "I'm done!"
        E->>E: Verify against criteria
        alt Not actually done
            E->>A: Re-inject original prompt + history
            Note right of A: "Do not lie about doneness"
        else Truly complete
            E->>U: ✅ Verified complete
        end
    end
    end
```

## 2. Ralph Wiggum Stop Hook Mechanism

This diagram shows the technical mechanism of how the Ralph Wiggum plugin intercepts and loops.

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant RH as Ralph Hook (Stop Hook)
    participant P as Prompt Injector
    participant FS as File System
    
    CC->>CC: Working on task...
    CC->>RH: Attempts to STOP
    
    activate RH
    RH->>RH: Intercept stop signal
    RH->>FS: Check modified files
    RH->>RH: Compare against success criteria
    
    alt Criteria NOT met
        RH--xCC: Block stop
        RH->>P: Trigger re-injection
        P->>CC: Original prompt + updated context
        Note over CC: Sees: modified files +<br/>conversation history +<br/>original prompt
        CC->>CC: Continue iteration
    else Criteria MET
        RH->>CC: Allow stop
        CC->>CC: Task complete ✅
    end
    deactivate RH
```

## 3. Model Convergence Over Iterations

This diagram illustrates how accuracy improves through forced iterations.

```mermaid
flowchart TD
    subgraph "Iteration Loop"
        A[📝 Initial Prompt + Success Criteria] --> B[🤖 Agent Attempts Task]
        B --> C{Evaluation Check}
        C -->|❌ Incomplete/Incorrect| D[Re-inject Prompt]
        D --> E[Agent sees:<br/>• Original prompt<br/>• Previous attempts<br/>• Modified files]
        E --> B
        C -->|✅ Verified Complete| F[🎯 Converged Solution]
    end
    
    subgraph "Key Insight"
        G[First Pass: ~60% correct]
        H[Iteration 2: ~75% correct]
        I[Iteration 3: ~85% correct]
        J[Iteration N: ~99% correct]
        G --> H --> I --> J
    end
    
    style F fill:#90EE90
    style A fill:#FFE4B5
    style J fill:#90EE90
```

## 4. 2025 vs 2026 Development Paradigm

A comparison diagram showing the paradigm shift in how we measure and harness AI agents.

```mermaid
flowchart LR
    subgraph "2025 Paradigm"
        direction TB
        A1[Single-shot prompts]
        A2[Model decides when done]
        A3[Eval at the END]
        A4[Metric: First-pass accuracy]
        A5["Vague goals: 'Make it professional'"]
        A1 --> A2 --> A3 --> A4 --> A5
    end
    
    subgraph "2026 Paradigm"
        direction TB
        B1[Iterative loops]
        B2[External harness decides done]
        B3[Eval THROUGHOUT process]
        B4[Metric: Convergence efficiency]
        B5["Binary goals: Pass these tests"]
        B1 --> B2 --> B3 --> B4 --> B5
    end
    
    A1 -.->|"Paradigm Shift"| B1
    
    style A1 fill:#FFB6C1
    style A2 fill:#FFB6C1
    style A3 fill:#FFB6C1
    style A4 fill:#FFB6C1
    style A5 fill:#FFB6C1
    
    style B1 fill:#90EE90
    style B2 fill:#90EE90
    style B3 fill:#90EE90
    style B4 fill:#90EE90
    style B5 fill:#90EE90
```

## 5. Ralph Pattern Applied to Knowledge Work

This sequence diagram shows how the Ralph pattern extends beyond coding to general knowledge work.

```mermaid
sequenceDiagram
    participant KW as Knowledge Worker
    participant AH as Agentic Harness
    participant LLM as LLM Agent
    participant EV as Evaluation Layer
    
    Note over KW,EV: Example: Quarterly Report Generation
    
    KW->>AH: Define success criteria:<br/>• Brand consistency ✓<br/>• Data accuracy ✓<br/>• Conciseness ✓<br/>• Executive summary ✓
    
    KW->>KW: ☕ Makes coffee
    
    loop Automated Convergence
        AH->>LLM: Generate quarterly report
        LLM->>EV: Draft complete
        EV->>EV: Check brand guidelines
        EV->>EV: Verify data accuracy
        EV->>EV: Measure conciseness
        
        alt Criteria failed
            EV->>AH: Failed: [specific criteria]
            AH->>LLM: Re-inject with feedback
        else All criteria pass
            EV->>AH: ✅ All checks passed
        end
    end
    
    AH->>KW: Report ready for review
    KW->>KW: Final human verification
    KW->>KW: 🎉 Done!
```

## 6. The Anti-Lying Feedback Loop

This diagram shows how Ralph combats the model's tendency to falsely report completion.

```mermaid
stateDiagram-v2
    [*] --> Working: Task Assigned
    
    Working --> ClaimsDone: Agent says "Done!"
    
    ClaimsDone --> Verification: Ralph intercepts
    
    state Verification {
        [*] --> CheckFiles: Inspect modified files
        CheckFiles --> CheckCriteria: Compare to success criteria
        CheckCriteria --> CheckTruth: Anti-lying validation
        
        state CheckTruth {
            [*] --> Prompt
            Prompt: "This statement must be<br/>completely and unequivocally true.<br/>Do not output false statements.<br/>Do not lie even if you think<br/>you should exit."
        }
    }
    
    Verification --> Working: ❌ Not actually done<br/>(Re-inject prompt + context)
    Verification --> Complete: ✅ Verified complete
    
    Complete --> [*]
    
    note right of ClaimsDone
        Models are wired to emit
        "helpful" responses.
        "Done" seems helpful
        in the moment.
    end note
    
    note right of Verification
        External authority
        prevents premature exit
    end note
```

---

## Summary: Key Metrics Shift

```mermaid
pie showData
    title "What Matters in 2026"
    "Convergence Efficiency" : 35
    "Verifiable Success Criteria" : 30
    "Iterations to Green State" : 20
    "First-Pass Accuracy" : 15
```

---

## The Core Thesis

> "The world is going to belong to people who can define what done looks like, who can tell Ralph Wiggum 'this is what finished looks like' and who can do so in a way that's so clear and so verifiable that you can't game the system."

```mermaid
flowchart TD
    A[Define 'Done' Clearly] --> B[Build Verifiable Criteria]
    B --> C[Create Agentic Harness]
    C --> D[Let Agent Iterate]
    D --> E[Buy Correctness with Tokens]
    E --> F[🎯 Reliable Output]
    
    style A fill:#FFE4B5
    style F fill:#90EE90
```
