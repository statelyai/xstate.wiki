## State Machine Schema
The state machine is always represented as a plain JavaScript object, or as JSON. The schema is closely aligned with [SCION-CORE](https://github.com/jbeard4/SCION-CORE#statecharts-model-schema), which itself is a plain JavaScript object representation of [State Chart XML](http://www.w3.org/TR/scxml/), a W3C recommendation.

There are a few small differences, though, in order to keep the schema as side-effect-free as possible:

- There is neither an `onEntry` nor an `onExit` property for state - these are unwanted side-effects.
- Each state can have a `states` property for nested states (replaces `substates` in SCION-CORE)
- There is no `$type` property.
- Each state can have an `initial: Boolean` property
- Each state can have a `final: Boolean` property
- The `history` state property has not been implemented yet.

### State Schema
```js
{
  id: 'green',       // (string) state ID
  initial: true,     // (boolean) is initial state? (default: false)
  final: false,      // (boolean) is final/accepting state? (default: false)
  states: [...],     // (States[]) array of nested States (default: [])
  transitions: [...] // (Transitions[]) array of Transitions (default: [])
}
```

_Note:_ A **machine** has the same schema as a **state**, as machines are just abstract states.

### Transition Schema
```js
{
  event: 'TIMER',           // (string) name/type of event
  target: 'yellow',         // (string) target state
  cond: (Signal) => { ... } // (function -> boolean) condition function (default: () => true)
}
```

### Signal Schema
```js
{
  type: 'TIMER' // (string) name/type of signal event
}

// A signal can be a plain string as well:
let signal = 'timer';
```

Signals can contain any arbitrary data. Signals can also be plain strings.
