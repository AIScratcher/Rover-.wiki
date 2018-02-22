<h1>The binary activation function</h1>
<h3>Another way for build a big neuronal network.</h3>

<p>At the last pull we implemented a new activation function based on the sigmoid and Heavside function.
The new function should only fire 1 or 0. To make this our function works  in 4 steps:
1. Sum the inputs
2. Run the sigmoid ( 1/(1 + e^-x) )
3. Calculate the Heavside function threshold 
4. As output get the result for the Heavside function 
</p>