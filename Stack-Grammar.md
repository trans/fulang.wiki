Every predicate take as its first argument the *conception*. We label this A. When any sentence is begun the conception, in it fully empty vessel state, is on the stack.

    A x y goes-to keep-x z comes-from 

In this way we convey an idea of an action of going to a place `y` from a place `z`. What is unique in this design is that we have specifically ensured it is part of the same action, `A`. When `A x y goes-to` is processed, we "consumes" all of these from the stack and replaces them with a new action B which is no longer an empty vessel, but rather the synergistic conception of the action so far conveyed. Next is an operator that informs us we will need to reuse the x argument from before. In a technical implementation this information would be available in a separate history stack where all prior consumed arguments are pushed as they are consumed. Now that the action `B` and the prior argument are again on the stack, we add `z`, the destination, and apply the predicate `comes-from`. This is also processed leaving us with the final conception the action, `C`.

    sa   keep prior argument
    se   keep prior argument
    so   keep prior argument
    sai  keep two prior arguments
    sei  keep two prior arguments
    soi  keep two prior arguments

