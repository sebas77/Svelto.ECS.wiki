## Communication in Svelto.ECS

One problem which solution has never been standardized by any ECS implementation is the communication between systems. This is another place where I put a lot of thought on and Svelto.ECS solves it in two novel ways. The third way is the use of the standard observer/observable pattern which is acceptable in very specific and uncommon cases.

###  

### DispatchOnSet/DispatchOnChange

We previously saw how to let engines communicate through entity components data polling. **DispatchOnSet<T>** and **DispatchOnChange<T>** are the only references (not value type data) that can be returned by entity components properties, but the type of the generic parameter T must be value type. The function names sound like event dispatcher, but instead they must be seen as data pushing methods, as opposite of data polling, a bit like data binding works. That's it, some times data polling is awkward, we don't want to poll a variable every frame when we know that the data changes rarely. **DispatchOnSet<T>** and **DispatchOnChange<T>** cannot be triggered without a data change, this will force to see them as a data binding mechanism instead of a simple event. Also there is no trigger function to call, instead the value of the data hold by these classes must be set or changed. There aren't great examples in the Survival code, but you can see how the **targetHit** boolean of the **IGunHitTargetComponent** works. The difference between **DispatchOnSet<T>** and **DispatchOnChange<T>** is that the latter triggers the event only when the data actually changes, while the former always.

### The Sequencer

Perfect engines are totally encapsulated and you can write the logic of that engine as a sequence of instructions using Svelto tasks and IEnumerators. However this is not always possible, as some times engines need to signal events to other engines. This is usually performed through entity data, especially using **DispatchOnSet<T>** and **DispatchOnChange<T>**, however like in the case of entities being damaged in the example, a series of independent and uncoupled engines are acting on it. Other times you want the sequence to be authoritative on the order of engines to call, like in the example where I want the death always happening for last. Not only a Sequence is very easy to use in this case, but it’s also very handy! Refactoring the sequence is super simple. <span style="text-decoration: underline;">So use IEnumerator Svelto Tasks for “vertical” engines and sequence for “horizontal” logic between engines.</span>

### Observer/Observable

I left the option to use this pattern especially for cases when legacy or not Svelto.ECS code must communicate with Svelto.ECS engines. For all the other cases, it must be used with extreme caution, as there is a high chance to abuse the pattern since it looks familiar to the coder new to Svelto.ECS and Sequencers are usually a better choice.

