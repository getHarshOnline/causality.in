Title: Q-HENA

[Read HTML](https://causality.in/q-hena/)

<a id="q-hena"></a>

# Q-HENA

What happens to a shared computation when one quantum unit has to start again? Q-HENA investigates how quantum units communicate, share memory and organise their work. [Follow two units through recovery](https://causality.in/q-hena/quantum-collective-computation/#recovery-is-collective-too).

<a id="quantum-units-learning-to-work-as-a-whole"></a>

## Quantum units learning to work as a whole

[Q-MUON](https://causality.in/q-muon/) studies what one quantum unit can do. Q-HENA asks how several of those units route contributions, share memory through entanglement and learn how to divide a task. It carries forward [HENA’s](https://causality.in/hena/) work on classical coordination and recovery while exploring different ways for units to interact.

- [Docs](https://docs.causality.in/q-hena/overview "Developer documentation") 

- [Learn](https://causality.in/q-hena/quantum-collective-computation/ "Use-case guide and practical applications") 

- [GitHub](https://github.com/getHarshOnline/Q-HENA "Explore on GitHub") 

- [Mentions](https://causality.in/q-hena/mentions/ "Writing that discusses or references this product") 

<a id="quantum-interaction-carrying-a-collective-task"></a>

## Quantum interaction carrying a collective task

Imagine a task that needs one joint operation from two units. The design has to account for what each unit prepares, when both can act and which measurements help answer the task.

1. 
   
   <a id="prepare-local-contributions"></a>
   
   ### Prepare local contributions
   
   Each Q-MUON unit prepares its local input and state. A joint operation also needs enough capacity for both units at the same time.

2. 
   
   <a id="connect-the-quantum-units"></a>
   
   ### Connect the quantum units
   
   The collective chooses a route and specifies how the units interact. If one unit has to restart, the collective needs to determine which preparation or interaction to repeat.

3. 
   
   <a id="read-the-collective-result"></a>
   
   ### Read the collective result
   
   The measurements have to contribute to the answer. A comparison counts preparation, communication, measurement and repeated work alongside local computation.

<a id="questions-about-a-quantum-collective"></a>

## Questions about a quantum collective

An improved answer could come from the quantum computation, from a better division of work, or from both. The comparison needs to distinguish them:

| Question | Keep the same | Compare |
| --- | --- | --- |
| What does quantum computation contribute? | Task and organisation | Relevant classical and quantum units |
| What does the organisation contribute? | Task and substrate | Learned routes, an imposed hierarchy and simpler arrangements |

Follow each contribution through the units, channels and memory, counting preparation, measurement and repeated work. [The collective-computation guide](https://causality.in/q-hena/quantum-collective-computation/#two-contributions-to-examine) explains these comparisons alongside recovery.

## Collection contents

- [Quantum collective computation](https://causality.in/q-hena/quantum-collective-computation/)

<section class="faq" itemscope="" itemtype="https://schema.org/FAQPage"><h2 id="questions-about-q-hena">Questions about Q-HENA</h2>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>How do Q-MUON and Q-HENA differ?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>Q-MUON’s design concerns one quantum unit. Q-HENA’s design concerns how a group routes work, communicates, remembers and organises itself.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>Why retain both HENA and Q-HENA?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>They investigate collective intelligence on different substrates. HENA remains the classical architecture; Q-HENA explores what quantum channels, state and memory change without discarding the classical work. Q-HENA has not demonstrated a quantum advantage.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>Why does recovery matter to the architecture?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>Units can restore an exact state, return to behaviour that looks the same under the declared observations, or restart. The collective has to keep the relationships its task needs across those differences, including any preparation and work that must be repeated.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>Where should I start with Q-HENA?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p><a href="https://causality.in/q-hena/quantum-collective-computation/" data-gazette-link="content:causality-project-q-hena#link-5" data-gazette-destination-kind="internal-native" data-gazette-destination-content="content:q-hena-docs" data-gazette-destination-site="site:causality" data-gazette-destination-relationships="collection-member" data-gazette-destination-theme="theme:lattice">Quantum collective computation</a> follows a joint operation between two units and what changes when one must restart. Developers can check the Rust crate in the <a href="https://github.com/getHarshOnline/Q-HENA" data-gazette-link="content:causality-project-q-hena#link-6" data-gazette-destination-kind="external">Q-HENA repository</a>. Quantum swarm coordination is not implemented yet, so today the crate only re-exports its dependencies.</p>&#10;</div></div>&#10;</details>&#10;</section>
