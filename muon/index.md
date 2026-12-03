Title: MUON

[Read HTML](https://causality.in/muon/)

<a id="muon"></a>

# MUON

A road closes just before a route request arrives. Can a small reasoning unit carry the notice into its answer? MUON studies how a unit uses earlier information and learns from experience. [Follow the route example](https://causality.in/muon/computation-state-and-learning/#how-an-earlier-notice-reaches-a-later-answer).

<a id="a-building-block-that-can-keep-learning"></a>

## A building block that can keep learning

A common interface lets the caller try an existing model first and test a unit that learns through the same calls. [HENA](https://causality.in/hena/) studies how several units work together.

- [Docs](https://docs.causality.in/muon/overview "Developer documentation") 

- [Learn](https://causality.in/muon/computation-state-and-learning/ "Use-case guide and practical applications") 

- [GitHub](https://github.com/getHarshOnline/MUON "Explore on GitHub") 

- [Mentions](https://causality.in/muon/mentions/ "Writing that discusses or references this product") 

- [Licence](https://github.com/getHarshOnline/MUON/blob/main/LICENSE "Read the source licence") 

- [Notices](https://github.com/getHarshOnline/MUON/blob/main/NOTICE "Read the distribution notices") 

<a id="experience-that-changes-the-next-computation"></a>

## Experience that changes the next computation

The road notice can change the next route, help with a later request or reveal a recurring mistake. [Follow what the unit does with each kind of experience](https://causality.in/muon/how-experience-changes-a-unit/).

1. 
   
   <a id="temporal-state-that-reaches-the-answer"></a>
   
   ### Temporal state that reaches the answer
   
   The unit combines the current question, earlier state and messages. The route it suggests should change when the road closes.

2. 
   
   <a id="experience-worth-retaining"></a>
   
   ### Experience worth retaining
   
   A unit marks the notice as useful. The store decides whether to keep it within its memory budget so a later request can use it.

3. 
   
   <a id="learning-across-episodes"></a>
   
   ### Learning across episodes
   
   Repeated mistakes change how the unit weighs notices in future tasks. Surprise adjusts the rate of learning within a stated limit.

4. 
   
   <a id="proposals-for-a-richer-structure"></a>
   
   ### Proposals for a richer structure
   
   If the same kind of error persists, researchers can try a change to how the unit routes computation. A separate comparison shows whether the change helps.

## Collection contents

- [Computation, state and learning](https://causality.in/muon/computation-state-and-learning/)
- [How experience can change a unit](https://causality.in/muon/how-experience-changes-a-unit/)

<section class="faq" itemscope="" itemtype="https://schema.org/FAQPage"><h2 id="questions-about-muon">Questions about MUON</h2>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>What exists today?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>Today the repository holds a draft of the slot contract, the interface every unit must honour, and a kernel that builds on MONAD. In front come a conformance suite, the tests that show a unit meets that contract, then adapters for open-weight models. No unit runs yet.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>Is MUON an adapter around an existing model?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>MUON starts with adapters for existing open-weight models. Later, a smaller model designed for MUON uses the same interface for inference, state, records, resources and lifecycle.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>How does MUON relate to Counsel and Pale?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>MUON studies a learning unit for the scale of work where <a href="https://rawthoughts.in/counsel/" data-gazette-link="content:causality-project-muon#link-4" data-gazette-destination-kind="cross-site" data-gazette-destination-content="content:counsel-introduction" data-gazette-destination-site="site:rawthoughts" data-gazette-destination-site-name="RawThoughts" data-gazette-destination-theme="theme:carrier">Counsel</a> supplies local judgments within <a href="https://rawthoughts.in/pale/" data-gazette-link="content:causality-project-muon#link-5" data-gazette-destination-kind="cross-site" data-gazette-destination-content="content:pale-project" data-gazette-destination-site="site:rawthoughts" data-gazette-destination-site-name="RawThoughts" data-gazette-destination-theme="theme:carrier">Pale’s</a> explicit organisation. HENA studies how such units learn to organise collectively. <a href="https://causality.in/about/" data-gazette-link="content:causality-project-muon#link-6" data-gazette-destination-kind="internal-native" data-gazette-destination-content="content:causality-about" data-gazette-destination-site="site:causality" data-gazette-destination-theme="theme:lattice">Causality’s About page</a> sets out how those directions connect.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>Does the design require many small units to win?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>No. The comparison includes many identical units, one stronger unit, a mixture and no swarm, with the full resource cost counted. A negative result can leave a useful unit interface and a stronger baseline.</p>&#10;</div></div>&#10;</details>&#10;<details class="faq-item" itemprop="mainEntity" itemscope="" itemtype="https://schema.org/Question">&#10;<summary itemprop="name"><h3>Where should I start with MUON?</h3></summary>&#10;<div class="faq-item__answer" itemprop="acceptedAnswer" itemscope="" itemtype="https://schema.org/Answer"><div class="prose-flow" itemprop="text"><p>Start with the road notice. <a href="https://causality.in/muon/computation-state-and-learning/" data-gazette-link="content:causality-project-muon#link-7" data-gazette-destination-kind="internal-native" data-gazette-destination-content="content:muon-docs" data-gazette-destination-site="site:causality" data-gazette-destination-relationships="collection-member" data-gazette-destination-theme="theme:lattice">Computation, state and learning</a> follows it into the next route answer and lays out the comparison between different reasoning units. <a href="https://causality.in/collections/composition-and-learning/from-unit-to-swarm/three-tests-for-a-reasoning-unit/" data-gazette-link="content:causality-project-muon#link-8" data-gazette-destination-kind="internal-native" data-gazette-destination-content="content:muon-a-shared-interface-is-not-an-equal-model" data-gazette-destination-site="site:causality" data-gazette-destination-theme="theme:lattice">Three tests for a reasoning unit</a> then explains why meeting an interface, being adequate for a task and replacing another model are separate claims.</p>&#10;</div></div>&#10;</details>&#10;</section>


Source code for [MUON](https://github.com/getHarshOnline/MUON) is credited to [Harsh Joshi](https://getharsh.in/about/).
