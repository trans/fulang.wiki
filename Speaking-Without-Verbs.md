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

To compensate for this, Lojban provides Modal Tags.


### Down with the Modal Tags

After careful consideration, I have realized that most of Lojban's modal tags are not case tags. Rather they are a short-hand for abstract predicates -- a way to more concisely add a secondary fact to a sentence. For example, `sepu'a` in-order-to-please, is just a way to say `se pluka` on an event abstraction of the rest of a sentence.

Consequently I have realized there are far fewer case tags then I realized. Still considerably more then Loglan's mere eleven -- we can be more precise than that, but nothing in the range of the hundred or two that I expected. Now I expect there will be no more than a few dozen. That might seem like a good thing, but it has a serious downside in that the semantic space is far less utilized. The same case tags will be repeated frequently, only out-done by the reiterations of `le` and `lo`.

I want to given an example, just to be clear about what I mean. Take the word `kam` as the root for `come/go`, than `kamdio` can mean place-that-is-gone-to. That makes perfect sense because `dio` is the tag of the first argument of `kam`. However, if one said `kamni'a`, literally `go down`, one might think that means place-below-that-is -gone-*to*. But it does not, because no where in that word is the idea of *to* actually mentioned. It could just as well be *from*, or *via*. In other words, strictly as given, it is non-nonsensical.

On the other hand, perhaps there is an opportunity here to solve the following issue with the grammar. Because the case tags when used to mark off a sumit are the same as the tags appended to root words, it can at times be a little daunting to decipher what is being said.

    mi kam-cu dio bajkam-dio ti.
    I go to the-place-run-to from here.

Notice the two uses of `dio`. While technically correct, one can see how a slight mishearing could lead one to think `mi kam-cu dio ti` -- I was coming here. If there were perhaps some additional dimension applicable to end-tags, e.g. `dia` and `diu` as meaningful variants of `dio`, then this (albeit minor) issue would be moot as would the issue of a such a limited set of case tags. That's kind of putting the cart before the horse, but it's worth consideration.
