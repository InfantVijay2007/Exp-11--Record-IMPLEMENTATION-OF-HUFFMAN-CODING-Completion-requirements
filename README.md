# Exp 11-Huffman-Coding
## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:
### Step1:
<br>
Get the input string.


### Step2:
<br>
Create tree nodes.


### Step3:
<br>
Main function to implement huffman coding.


### Step4:
<br>
calculate frequency of occurence.


### Step5:
<br>
print the characters and its huffmancode.


## Program:

``` Python
# Step 1: Get the input string
input_string = "huffman coding"  # Example input string
# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
