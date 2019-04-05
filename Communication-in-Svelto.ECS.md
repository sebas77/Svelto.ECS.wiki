[[**Outdated, going to be updated**]]

## Communication in Svelto.ECS

One problem which solution has never been standardized by any ECS implementation is the communication between systems. This is another place where I put a lot of thought on and Svelto.ECS solves it in two novel ways. The third way is the use of the standard observer/observable pattern which is acceptable in very specific and uncommon cases.

###  

### DispatchOnSet/DispatchOnChange

We previously saw how to let engines communicate through entity components data polling. **DispatchOnSet<T>** and **DispatchOnChange<T>** are the only references (not value type data) that can be returned by entity components properties, but the type of the generic parameter T must be of value type. The function names sound like event dispatcher, but instead they must be seen as data pushing methods, as opposite of data polling, a bit like data binding works. That's it, some times data polling is awkward, we don't want to poll a variable every frame when we know that the data changes rarely. **DispatchOnSet<T>** and **DispatchOnChange<T>** cannot be triggered without a data change, this will force to see them as a data binding mechanism instead of a simple event. Also there is no trigger function to call, instead the value of the data hold by these classes must be set or changed. There aren't great examples in the Survival code, but you can see how the **targetHit** boolean of the **IGunHitTargetComponent** works. The difference between **DispatchOnSet<T>** and **DispatchOnChange<T>** is that the latter triggers the event only when the data actually changes, while the former always.

The idea is that you should always design your engines for data polling and use pushing just for performance as polling every frame could be costly. Any time you use dispatch in such a way you can't replace it with data polling, it's a mistake.

### The Sequencer

The Sequencer has been introduced to solve just one specific need that should rarely rise when order of execution of engines must be guaranteed. Usually engines must be highly encapsulated (no public functions, no public states) and totally independent from each other (removing engines should not break the execution of other engines), however seldom it may be necessary to execute the logic encapsulated in some engines in a given order. The Sequencer solve this problem and, through the use of conditions, can actually create more complex paths including branches and loop. Its use must be limited to very specific situations.
a Sequencer can: 
* ensure the order of execution through one step only (one step executes in order several engines)
* ensure the order of execution through several steps. Each engine inside each step has the responsibility to trigger the next step through the use of the Next() function
* create paths with branches and loop using the Condition parameter.

### Observer/Observable

I left the option to use this pattern especially for cases when legacy or not Svelto.ECS code must communicate with Svelto.ECS engines. For all the other cases, it must be used with extreme caution, as there is a high chance to abuse the pattern since it looks familiar to the coder new to Svelto.ECS and Sequencers are usually a better choice.

