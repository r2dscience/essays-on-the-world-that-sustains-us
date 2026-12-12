# Why Things Do Not Simply Run Backward

A full bowl can return to the same mark each morning. A film offers a more exacting kind of return. Imagine a glass falling from a table. It strikes the floor and shatters. The pieces scatter, and water spreads across the tiles.

Now play the film backward.

The water gathers. The pieces of glass arrange themselves into a cup. The cup rises from the floor and settles on the table. Everything happens in precisely the wrong order, and everyone knows it.

The strange thing is that much of our most successful mathematics is less troubled by this reversal than we are. In the appropriate classical description, if we reverse all the relevant motions and run the clock backward, we can construct another mathematically admissible motion. The equations describing a collision do not always arrive with an instruction that says which of two time directions must be called the future.

Why, then, do we live in a world in which glasses break rather than reassemble?

The question brings us back to the difference between a performance and the conditions under which it is realized. In Chapter 10, we began thinking of equations as the language of scientific stories. Masses, molecules, and particles are their protagonists. Space and time provide the setting in which those protagonists act. The equations can describe their performances with astonishing precision.

But a description of an allowable performance does not, by itself, identify the enclosing relation that makes a particular direction of performance physically realized.

## The Script Does Not Choose the Performance

A scientist can write an equation for the motion of a falling body. The body accelerates in a gravitational field. The equation describes how position and motion are related under the assumed conditions. We can calculate when the glass will reach the floor and, with a more elaborate model, how it will fracture and where some fragments will go.

Each refinement is an achievement. The equations are not decorations. They let us design structures, predict failures, and construct technologies that repeatedly work.

Yet we should ask what the equations have been given. They are written for objects that have already been identified, variables that already possess meanings, and conditions under which those variables are supposed to describe the world. The glass has been selected as an object. The floor is part of the environment. Gravity, contact forces, material properties, and initial conditions have been specified. A chosen time coordinate orders the account.

Only then does the calculation begin.

An equation may be time-reversal symmetric, in the sense that a properly transformed reversed motion also satisfies it. That fact does not make every recorded movie reversible under the conditions of the actual experiment. Nor should we exaggerate the symmetry. Some physical interactions violate time-reversal symmetry,^[50](notes-and-references.qmd#abr12-mesons)^ and equations written for dissipative macroscopic processes explicitly distinguish directions. The puzzle concerns the large part of microscopic mechanics whose reversible form does not, on its own, explain ordinary thermodynamic irreversibility.

I think our attachment to the equations makes the puzzle harder to see. We have written a compelling scientific story, with protagonists who obey exact rules. Then we ask those protagonists to explain why the entire world has a preferred direction. We may have asked a description of local action to provide a relation that was not included in its own state definition.

R²D begins from an established count order: the enclosing boundary defines distinguishable states, compatible realizations, and possible-count support before local trajectories are assigned explanatory priority.

This is not a replacement for mechanics. It is a claim about what mechanics presupposes when it becomes a physical explanation.

## One Coin at a Time

Return to the ten coins introduced in Chapter 4. Arrange them in a row, all showing heads. There is only one assignment compatible with the description *ten heads*.

Now change one coin.

One head becomes a tail. The ensemble reads nine heads and one tail. There are ten different assignments that would give this same ensemble reading, depending on which coin changed. A second change, involving a different head, gives eight heads and two tails. There are forty-five assignments compatible with that collective state. Five heads and five tails admits two hundred and fifty-two assignments.

These numbers belong to the landscape before any particular change occurs. Turning a coin over does not manufacture the other arrangements that could realize the same collective state.

Notice something else. We have not tossed all ten coins into the air and sampled a completely new configuration. We have changed the local arrangement by a single step. After one change, the ensemble can move to an adjacent head–tail count, or the change can be reversed. The route through the landscape remains visible.

In 1907, [Paul and Tatiana Ehrenfest](https://www.lorentz.leidenuniv.nl/IL-publications/sources/Ehrenfest_07b.pdf) described a game we can play with these ten coins. They used numbered balls and two urns. Draw a number at random, giving each number an equal chance. Move the ball with that number to the other urn, and put the number back so it can be drawn again. For our coins, number the positions from one to ten. Each time a number is drawn, turn over that coin. With two tails showing, eight of the ten numbers would give us a third tail. Two would take us back to one. At five tails the choice divides evenly.

The rule describes one possible model of realization. It is not a physical law deduced from coin multiplicity. Without a rule for selecting and changing positions, the count landscape alone does not give us a sequence of events, a transition rate, or a future outcome. We learned that distinction from Boltzmann in Chapter 5.

But the sequence reveals a crucial ordering. [The possible state classes and their multiplicities were already defined](https://github.com/r2dscience/r2d-canon-publication/blob/main/canon/part-i.md#appendix-b-worked-coin-example). The selected coin realizes one compatible local transition. It does not create the collective classification or the number of ways that classification could have been realized.

A move toward fewer arrangements is still allowed. Five tails can become four, then four can become three. The corresponding counts fall from 252 to 210 to 120. By a sequence of such moves the coins can return to all heads.

It would therefore be wrong to say that multiplicity, all by itself, acts like a hand forcing each coin toward the middle. **A count is not an invisible motor.** Directional statistical behavior requires a specified realization rule and, in the more general R²D framework, the relation between enclosing compatibility, bias, and retained constraint.

Write down the numbers as you draw them. After ten moves, hand the list to someone across the table and ask them to read it from the bottom up, turning over each coin they name. Every coin will end exactly as it began. Now look at the slip of paper. It carries a record of the afternoon in which the coins went nowhere, if all you compare is the first row of heads with the last.

If the ensemble returns to all heads, has its history been erased? The collective classification has returned. The sequence of changes has not been unmade. Someone selected the positions; a record may exist; the experiment took place in a room. The larger occurrence can contain relations that the ten-heads reading does not preserve.

We need the boundary before we can answer what *return* means.

@fig-return-not-reversal illustrates the difference between local reversibility, the enclosing possibilities of a next move, and the return of a readable state.

![Why things do not simply run backward. With two tails among ten distinguishable coin positions, the stipulated one-coin flip rule admits two distinct flips to one tail and eight distinct flips to three tails. The corresponding ensemble states have 10, 45, and 120 compatible arrangements. Every individual flip has a reverse; the counts do not themselves specify which flip occurs. Flipping one coin and then flipping it back restores the initial arrangement but does not erase the two occurrences. Returning coordinates are not returning worlds.](Why-Things-Do-Not-Simply-Run-Backward.png){#fig-return-not-reversal fig-alt="The left panel shows ten coins with two tails, with two possible flips toward one tail and eight toward three tails, together with the multiplicities of the three states. The right panel shows a highlighted coin flipped and then flipped back, restoring the original arrangement after two occurrences." fig-align="center" width="90%"}

## What Boltzmann Could Not Get from Motion Alone

Ludwig Boltzmann faced a deeper version of this difficulty. His statistical mechanics connected the macroscopic behavior of matter to the many microscopic arrangements compatible with its observable states. He developed equations for how a molecular velocity distribution could change through collisions and a theorem describing its tendency toward equilibrium under specified assumptions.

The achievement was extraordinary. It helped explain how a gas, whose molecules move in innumerable ways, could display a reproducible thermodynamic direction.

But there was an objection. Josef Loschmidt pointed out that if the underlying motions could be reversed, a trajectory approaching equilibrium should possess a reversed counterpart moving away from it. How could reversible dynamics, by themselves, require one universal direction?

The objection did not show that gases fail to approach equilibrium in ordinary experiments. It showed that the argument depended on more than the reversible molecular equations. Statistical assumptions, admissible preparations, and the way molecular states were described mattered to the account.^[51](notes-and-references.qmd#abr12-incoming)^ Later discussions made those assumptions part of the explicit scientific question.

Boltzmann had discovered a way to relate enormous multiplicities to observed regularity. The difficulty was to distinguish the possible arrangements from the additional conditions under which their realization has a directional statistical character.

This is one reason R²D begins with the count boundary. The mathematical performance of a molecule is an extraordinarily useful description of local realization. The enclosing organization determines what a state means and what larger conditions its transitions must satisfy. [R²D's proposed second-law architecture](https://github.com/r2dscience/r2d-canon-publication/blob/main/canon/part-ii.md#chapter-5--boltzmann-loschmidt-and-the-location-of-irreversibility) then places directional support in enclosing compatibility and retention, not in a molecule that privately knows which way time should go.

That proposal has to make correct physical predictions. Specifying a boundary is not, by itself, an empirical derivation of the second law. But it prevents us from trying to derive the whole direction from a microscopic story that has omitted the conditions needed to distinguish one direction from another.

## The Vessel and the Missing Boundary

Consider two connected vessels separated by a partition. One initially contains gas; the other is empty. Open the partition and, in an ordinary experiment, the gas spreads into the available volume.^[52](notes-and-references.qmd#abr12-joule)^

The usual explanation refers to molecular motion and the immense number of arrangements compatible with the more widely distributed gas. It is a successful explanation, provided we state the assumptions under which those possible arrangements acquire statistical weight and the gas was prepared.

But before counting anything, we have identified the vessel, the partition, and the distribution that counts as its state. A molecule crossing an opening does not independently define the enclosing volume, and one collision does not determine how many arrangements belong to the collective description *gas distributed throughout both vessels*.

Imagine that we could specify a complete reverse microscopic condition for the combined system, including every relevant molecule and the environment with which it interacted. Reversible mechanics allows us to contemplate extraordinary reverse evolutions in its appropriate domain. The reason ordinary experiments do not display them cannot be simply that a single molecule is unable to move in the opposite direction. It concerns the preparation and realization of the complete physical conditions.

This is why the enclosing boundary is essential. An experiment with an open partition differs from one with a closed partition. The same molecular species can participate in both, but the available collective relations are different. Change the enclosure and the problem changes.

Even if the gas were later found wholly on its original side, that occupancy would not by itself undo the larger sequence of opening, motion, measurement, and environmental exchange. The initial-looking state would be a new occurrence, unless the whole relevant history and its relations had also been reversed.

Local state recurrence and reversal of an enclosing occurrence are not equivalent claims.^[53](notes-and-references.qmd#abr12-recurrence)^

## The Glass Has More Than One Audience

We can now return to the falling glass. The film recorded a portion of the event: visible fragments, a table, and the floor. It may not have recorded the sound spreading through the room, the microscopic rearrangement of material, thermal exchange with the surroundings, or the responses of the people who saw it fall.

To reverse the film is straightforward. To specify a physical reversal of the complete event is a different task. Every relevant exchange would need a corresponding reversal under the same physical description. Simply collecting the fragments and lifting the reassembled glass onto a table would not restore the conditions that preceded its fall.

Here the difference between scientific story and physical occurrence is unusually stark. The reversed movie can be perfect as a representation. It can even be assembled frame by frame with exact mathematical symmetry. But it has not thereby supplied a complete physically realized reversal of everything the original event involved.

Our problem is often not that equations are wrong. It is that we have asked them to answer a question beyond the boundary of the variables we chose to put into them.

In 1950, [Erwin Hahn](https://doi.org/10.1103/PhysRev.80.580) reported an experiment in which a fading signal could be made to return. A radio pulse applied to a liquid in a magnetic field brought nuclear spins into step. Their small differences in precession frequency soon carried them out of step, and the signal faded. Hahn applied a second pulse. After another interval as long as the first, a signal rose from the sample again. He called it a spin echo.

The striking thing about the echo is *when* it arrives. Change the time of the second pulse and the echo moves with it. Its return is itself a record of something that happened between the first signal and this one.

A heart returns to the beginning of its pressure–volume loop while blood circulates. A turbine returns to a mechanical orientation while work has been delivered. A conversation can end where it began, with two people standing in the same room, yet neither person's experience need be as it was before.

Returning coordinates are not returning worlds.

## Entropy Is Not a Substance

Scientists properly speak of entropy production in thermodynamics. Within that physical framework, the phrase refers to well-defined balances and irreversible processes. We can calculate dissipation, compare experimental conditions, and establish useful inequalities. The language is indispensable to many branches of engineering and science.^[54](notes-and-references.qmd#abr12-entropy-balance)^

R²D does not deny those measurements. It distinguishes the thermodynamic balance from a primitive interpretation in which an event creates the underlying possibilities as though they were a material substance.

At the counting boundary, entropy describes multiplicity: how many compatible realizations belong to a specified readable state. The possibilities are not manufactured when a coin changes from heads to tails. What changes is the realized state, the relations available to subsequent realization, and what the enclosing occurrence retains or exports.

If we mistake multiplicity for something pushed around by molecules, we may write a successful statistical model while assigning the organizing role to the wrong protagonist. If instead we insist that entropy can never be used as a physical state or balance quantity, we lose the very thermodynamic experiments that motivate the inquiry. The distinction is between a valid physical read and the authority we attribute to its microscopic story.

A directional law cannot be supplied by mere multiplication of local reversals. Nor does a more numerous set of arrangements force every step of a particular trajectory. R²D's claim is that the directional relation belongs to the enclosing organization, with the admitted possibilities and retained constraints defined before its local realization is described.

## The Comfort of Return

We have a human reason for finding time reversal irresistible. We want to take back a sentence, unmake a mistake, return to the moment before an injury, or restore someone we have lost. Our memory supplies a portrait of the earlier world, and we imagine that reproducing the portrait would reproduce the world itself.

Sometimes we can restore a condition. We can rebuild a glass, repair a relationship, restore a damaged ecosystem, or bring a heart back into a healthy rhythm. Such work matters because it is a new and consequential occurrence in a world that has continued. It does not erase the events that made restoration necessary.

The equations of science are unusually disciplined stories. They give us precise accounts of how selected protagonists can act. Their success should inspire respect, not the assumption that the equations themselves must contain the entire world and its direction.

The physical arrow is not hidden as a private intention inside a coin or a molecule. Nor is its existence established by replaying a sequence of local actions and calling the sequence irreversible. We have to specify what whole is changing, what it can realize, and which enclosing relations make its directed occurrence possible.

The local performance can be reversed on paper. The enclosing world requires its own explanation.

This is the beginning of a larger difficulty. We have built scientific stories whose equations work so well that we forget the boundaries within which the stories were defined. When two such stories are asked to describe one world while retaining incompatible state identities, a paradox can appear.

The next essay asks whether some of our greatest scientific paradoxes tell us less about a contradictory universe than about the limits of the stories we insist on combining.

**R²D in brief.** To decide whether a change has been reversed, R²D begins at the boundary where its consequences are retained. A local cycle can close exactly while an enclosing process retains a new distinction. Running the local motions backward specifies a possible sequence for the parts. Restoring the whole would also require conditions compatible with undoing what the whole retained. Motor enzyme cycles cannot be reversed without reversing the catalyzed reactions, the heart beats, the blood circulation, and the cyclist's progress that it helped to realize.

R²D looks for thermodynamic direction in the unequal possibilities for continuing the enclosing process under its constraints. Reversible trajectories do not define that direction.

<!-- Editorial grounding: R²D Part I, especially Appendix B (the ten-coin construction defines a possible-count landscape, not primitive toss kinetics); Part II (thermodynamic direction, Boltzmann, molecular chaos, Gibbs); Addenda 100, 103, 105 and 107 (local closure, realization, and enclosing compatibility). The single-coin selection/inversion procedure is an explicitly stipulated illustrative kinetic rule, not a canon axiom. Ordinary thermodynamic entropy production and the R²D primitive multiplicity relation have different explanatory roles. Historical/scientific context: Stanford Encyclopedia of Philosophy, “Boltzmann's Work in Statistical Physics” and “Thermodynamic Asymmetry in Time.” -->