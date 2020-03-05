## How to write a new rule:

Each rule is based off the abstract class Rule. This currently contains 3 core pieces:
1. handleEvent() - respond to a user event and possibly do something in response.
2. getExplanation() - output instructions on how to use this rule
3. priority - how this rule is ordered compared to other rules.


