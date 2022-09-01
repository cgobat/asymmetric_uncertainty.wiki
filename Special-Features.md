In addition to the methods and attributes laid out in the [API Reference](API-Reference#asymmetric_uncertaintya_u), The `a_u` class has a multitude of built-in features that increase its utility.

## Intelligent display formatting

Where possible (i.e. in Jupyter notebooks), if the output of a codeblock is an instance of `a_u`, the number will intelligently display itself using $\LaTeX$ math typesetting. For example, take the following code cell examples:
```python
A = a_u(3.0,0.2,0.4)
A
```
$3.0_{-0.4}^{+0.2}$
```python
B = a_u(3.0,0.3,0.3)
B
```
$3.0\pm0.3$

## "Strict" inequalities

The `<<` and `>>` operators (defined by `__lshift__` and `__rshift__`) are overloaded for the `a_u` class, enabling their use instead as comparison operators denoting "significantly less than" and "significantly more than", respectively. This aligns with the common mathematical notation of the $\ll$ and $\gg$ symbols. In practice, they work like less than and greater than operators for numerical comparisons, with the added criteria that the two quantities must lie exclusively outside one another's error bars, in other words, the nominal distributions do not overlap. This can be formally expressed as $(A_{-\sigma_{A_-}}^{+\sigma_{A_+}} \ll B_{-\sigma_{B_-}}^{+\sigma_{B_+}}) \iff (A+\sigma_{A_+} < B-\sigma_{B_-})$. Similarly, $(A_{-\sigma_{A_-}}^{+\sigma_{A_+}} \gg B_{-\sigma_{B_-}}^{+\sigma_{B_+}}) \iff (A-\sigma_{A_-} > B+\sigma_{B_+})$.

An example:
```python
A = a_u(3.0,0.2,0.4)
B = a_u(2.5,0.3,0.3)
display(A)
display(B)
```
$3.0_{-0.4}^{+0.2}$<br/>
$2.5\pm0.3$
```python
A>B
```
`True`
```python
A>>B
```
`False`