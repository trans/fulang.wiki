Case tags are 

Is it possible to speak without the use of verbs? As it turns out, not only can we, but from a variant perspective we already do. To understand this, consider the difference between the following two statements.

    I ran down the pig.
    I ran down the street.
    I ran over the cat.

----

There are three kinds of statements, those that describe a *state*, those that describe a *change of state* and those that *request a change of state*.

We can break down the components of any statement into a set of binary designations, similar in nature to case tags. Each of these takes as it's first argument the *conception* that is being described, typically an *action*. Let's designate this as `A`.

    Actor(A, me),
    Route(A, street),
    Manner(A, run).

This might seem like a trick, to place the verb in *manner case*. But it is not a trick at all, as can be seen from simply removing that portion of the description.

    Actor(A, me),
    Route(A, street).

Without the manner, we still see that the actor took a route, whether the actor ran, walked, swam, or used any of a million other manner of transport, it not specified. And yet, this description is still perfectly cogent. The description does feel flat without the manner, but that is simply because we are accustomed to every sentence having a verb. Remember we are describing an action --a change of state. Something is changing. The art of communication is to provide enough bits of description that the reader or listener can infer the intended meaning, a reasonable facsimile of the original conception.

So now we can say things without verbs.

    Actor(A, me),
    Destination(A, home).
    Origin(A, school).

So what are the ramifications of this to the theories of grammar? The verb has served as the central pillar of all grammatic understand of language since ... (sanskrit scholar). In modern times verbs have been viewed as a loose analog to the logical predicate. We can see this is the works of James Cook Brown who took that notion to its extreme conclusion with Loglan by making all words predicates. Brown's system works admirably as long as one is willing to look past certain holes in the application of its theory. The optional case tag system ... The modal tags of Lojban exemplify the limitations of the predicate model. Consider the definitions of the Lojban words for *run* and *go*.

    barja - x1 runs on x2 using limbs x3 with gait x4
    klama - x1 goes to x2 from x3 via x4 using means x5

It is quite natural for speaker of any natural language to speak of running to a destination. Not so for Lojban. To convey this idea one must use another word, a compound word formed from these two predicates. 

    bajykla - k1 runs to destination k2 from origin k3
              via route k4 using limbs b3 with gait b4.

Now what if wished want to add an additional clause. Perhaps the run is for a charity and we wished to describe the purpose of the run in our statement. No argument is provided for this in bajykla. Is there yet another word we can use? Not that I am aware, but we could of course make a new word. Yet, if we continued on in this technique for every conceivable facet of predication we would eventually end up with a dictionary that makes the Oxford Unabridged look rather quaint. An alternate approach would be to overload one word with every conceivable argument. But bajykla already has six arguments, one more than is allowed for any root word. Trying to remember five arguments on the bases of order is difficult enough -- argument four and five often are confused. Defining words with dozens of arguments is simply impractical, not to mention grammatically awkward.

To compensate for this, Lojban provides Modal Tags...

Is there a way to salvage the predicate system without resorting to modal tags? To do this would require a sophisticated predicate conjunction system that allow a speaker to combined predicates on the fly.

Consider barja and klama agian. A word designer took the time to marry them together in an orderly fashion and struct the compound term barykla. How could a normal speaker perform this task on they fly? 

Clearly the naive approach is just to combine the words and make the arguments in order.

    klama-barja - x1 goes to x2 from x3 via x4 using means x5,
                  x6 runs on x7 using limbs x8 with gait x9.

The issue of an exorbitant number of argument aside, it becomes immediately evident that positions x1 and x6 refer to the same role. This role, of the subject or actor, is very common. So we might assume the first arguments will always merge. However, this will not work in every case. Some predicate do not describe actions. Other may be organized in a passive tense. Moreover, arguments x4 and x7, as well as x5 and x8, might also refer to the same roles. We might be able to correct the issue by giving each argument of a predicate a *type*. When merging two predicates, if two types are the same than they are taken to be the same argument. This seems like a very good idea! But not coincidentally, this just leads us back to case tags. Argument types are essentially the same concept as case tags. And the same difficulties of assigning them in a consistent and universal fashion plague this approach. It could be done, of course, but then we may just as well use case tags.

Another approach is just to ignore the overlap of arguments and let the listener make that necessary assumptions. Thus if the speaker fills place x1 or x6, the meaning is the same. If they fill both x1 and x6 then it must be assumed they describe the same entity in two different ways, otherwise the statement is simply non-nonsensical. In the case of "using", if both are given, it is easy enough to assume two complementing means (e.g. legs and shoes). In other words, meaning of the combination is partly left to interpretation and context.

Is there a way the would avoid case tags and yet allow the speaker to be more precise? There is. But it might not be usable in practice. Instead of just combining the terms as we have with a metaphorical dash, we might combine them with a conjunction that literally describes the merger. For instance, we say `klama sa'a barja` where "sa'a" instructs the listener to merge the first arguments of the words.

    klama xa'a barja - x1 goes/runs to x2 from x3 via x4 using means x5
                       on x7 using limbs x8 with gait x9.

Much better, but it is easy to see how difficult this could prove to implement. What happens when the speaker tries to merge two arguments that aren't exactly the same, or worse, not at all the same? Perhaps we can limit the merger to eliminations, rather than mergers.

    klama xa barja - x1 goes/runs to x2 from x3 via x4 using means x5
                     on x7 using limbs x8 with gait x9.

Here `xa` simply removes the first argument of the second word. This pushes us back into the territory of interpretation a bit. The listener must infer from this elimination that the first argument of the first predicate is taking over the combined role of runner and goer. But that is a rather easy interpretation to make. In effect, we are leaving it to the speaker and listener to infer argument types from the meanings of the predicates and mutually interpret the conjunction without being overly obtuse, nor over type-strict.


### Down with the Modal Tags

After careful consideration, I have realized that most of Lojban's modal tags are not case tags. Rather they are a short-hand for abstract predicates -- a way to more concisely add a secondary fact to a sentence. For example, `sepu'a` in-order-to-please, is just a way to say `se pluka` on an event abstraction of the rest of a sentence.

Consequently I have realized there are far fewer case tags then I realized. Still considerably more then Loglan's mere eleven -- we can be more precise than that, but nothing in the range of the hundred or two that I expected. Now I expect there will be no more than a few dozen. That might seem like a good thing, but it has a serious downside in that the semantic space is far less utilized. The same case tags will be repeated frequently, only out-done by the reiterations of `le` and `lo`.

I want to given an example, just to be clear about what I mean. Take the word `kam` as the root for `come/go`, than `kamdio` can mean place-that-is-gone-to. That makes perfect sense because `dio` is the tag of the first argument of `kam`. However, if one said `kamni'a`, literally `go down`, one might think that means place-below-that-is -gone-*to*. But it does not, because no where in that word is the idea of *to* actually mentioned. It could just as well be *from*, or *via*. In other words, strictly as given, it is non-nonsensical.

On the other hand, perhaps there is an opportunity here to solve the following issue with the grammar. Because the case tags when used to mark off a sumit are the same as the tags appended to root words, it can at times be a little daunting to decipher what is being said.

    mi kam-cu dio bajkam-dio ti.
    I go to the-place-run-to from here.

Notice the two uses of `dio`. While technically correct, one can see how a slight mishearing could lead one to think `mi kam-cu dio ti` -- I was coming here. If there were perhaps some additional dimension applicable to end-tags, e.g. `dia` and `diu` as meaningful variants of `dio`, then this (albeit minor) issue would be moot as would the issue of a such a limited set of case tags. That's kind of putting the cart before the horse, but it's worth consideration.
