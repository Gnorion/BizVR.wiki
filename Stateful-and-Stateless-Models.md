# Stateful and Stateless Models
Generally, when a decision is executed, data is passed in, the rules execute and a result is returned.
Such decisions are considered stateless if they have no knowledge of previous executions.

A stateless decision can always be made stateful by passing in additional information that contains the state but this puts the burden on the rules to figure out where to resume execution. Information about state could also be saved in a database.

This often makes the rules more complex since they now need not only the rules that solve the business problem but also rules to deal with state.