# with-code

Explains the paper alongside its open-source code on GitHub.

Explanations are in English or German only. Leave quoted code unchanged; if its comments are in another language, translate them in the text around it.

## How to use

- Clone or browse the paper's GitHub repository
- Find the core implementation
- Show and explain the key excerpts
- Map the paper's concepts to the code

## Example

````markdown
The gating mechanism from the paper is implemented like this:

```python
# engram/model.py
def compute_gate(self, hidden_state, memory_key):
    # alignment score between hidden state and memory key
    score = torch.matmul(hidden_state, memory_key.T)
    gate = torch.sigmoid(score / self.temperature)
    return gate
```

The gate value is simply the dot product of hidden state and memory key,
squashed to between 0 and 1 by a sigmoid.
````

## Use for

Readers who want to reproduce the work or understand the implementation in detail
