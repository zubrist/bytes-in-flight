## ``` Q1 [2022 Honours CC-8 - Q1(e)]``` How does a single bit error differ from a burst error? [2 Marks]
* **Single-Bit Error**: Only **one bit** in the data unit is inverted (0 to 1 or 1 to 0) during transmission . It occurs infrequently in digital communications .
* **Burst Error**: **Two or more bits** in the data unit are corrupted . The burst length is measured from the first corrupted bit to the last corrupted bit in the sequence. Burst errors are common in real media due to noise spikes exceeding 1-bit durations .

## ```Q2 [2022 Honours CC-8 - Q1(d)]``` What is Minimum Hamming distance? [2 Marks]

- Minimum Hamming Distance ($d_{\min}$): The smallest Hamming distance between any pair of valid codewords in a block coding scheme .
- It defines the error capabilities of the code:
- To detect up to $s$ errors: 
$d_{\min} \ge s + 1$ .
- To correct up to $t$ errors: 
$d_{\min} \ge 2t + 1$ 

## ```Q3 [2022 Honours CC-8 - Q4(a)] ``` Discuss the advantage of two dimensional parity over simple parity. Explain with suitable example. [4 Marks]
Advantage: Simple 1D parity appends a single bit per block and can only detect single-bit (or odd-numbered) errors, failing completely on even-numbered errors [cite: 36, 37, 247]. Two-Dimensional (2D) parity organizes data into rows and columns, appending parity bits to each row and column [cite: 249, 302]. This enables:
- Detection of 1, 2, and 3-bit errors [cite: 302].
- Detection of burst errors up to column length $m$ [cite: 250].
- Error Correction: Single-bit errors can be corrected because the intersection of the bad row parity and bad column parity isolates the exact bit position.

Example: Suppose a $3 \times 3$ matrix has bit $(2,2)$ corrupted:
```text
    Data: 101 (Row Parity: 0)
          0E1 (Row Parity FAIL -&gt; Row 2)
          110 (Row Parity: 0) 
    Col Parities: 0 F 0 (Column 2 FAIL)
```
The error is isolated at Intersection (Row 2, Column 2) and flipped back to 0.

## ```Q4 [2022 Honours CC-8 - Q4(b)]``` Given a 10 bit sequence 1010011110 and a divisor 1011\. Find the CRC. [6 Marks]

**Solution**: 
1. Data $M = 1010011110$, Divisor $G = 1011$ (Degree $r = 3$).
2. Append $r=3$ zeros to $M$: $1010011110000$.
3. Modulo-2 Division of $1010011110000$ by $1011$:
    ```text
    1011 | 1010011110000
          1011
          ----
           1000
           1011
           ----
            1110
            1011
            ----
             1010
             1011
             ----
              0010
              0000
              ----
               0100
               0000
               ----
                1000
                1011
                ----
                 0110
                 0000
                 ----
                  1100
                  1011
                  ----
                   0110
                   0000
                   ----
                    110
    ``` 
4. The remainder after division is $110$, which is the CRC.
5. Append the CRC to the original data to form the transmitted frame: $1010011110110$.

## ```Q5\. [2021 Honours Fifth Paper - Q8(a)]```Explain the function of physical layer and data link layer. 

**Solution**:
- **Physical Layer**: Responsible for the transmission and reception of raw bit streams over a physical medium. It defines the hardware elements involved, such as cables, switches, and network interface cards, and specifies the electrical, optical, or radio signals used for communication.

- **Data Link Layer**: Ensures reliable transmission of data frames between two nodes connected by a physical layer. It handles error detection and correction, flow control, and frame synchronization, providing a link-level service to the network layer above.

more specifically, the physical layer deals with the actual hardware transmission, while the data link layer ensures that the data is correctly framed and error-free before passing it to the network layer.

It is important to note that the physical layer does not concern itself with the content of the data, only with the transmission of raw bits, whereas the data link layer adds structure and reliability to the communication process.
In summary, the physical layer is concerned with the transmission of raw bits over a physical medium, while the data link layer ensures that these bits are organized into frames and transmitted reliably between adjacent nodes.

## ```Q6\. [2018 General Paper-IV - Q3(a)]``` Find the transmitted codeword for data 10011101 using CRC polynomial $x^3 + 1$. [5 Marks]
**Solution**:
1. Data $M = 10011101$.
2. CRC polynomial $G = x^3 + 1 = 1001$ (Degree $r = 3$).
3. Append $r=3$ zeros to $M$: $10011101000$.
4. Modulo-2 Division of $10011101000$ by $1001$:
    ```text
    1001 | 10011101000
          1001
          ----
           0011
           0000
           ----
           0111
           0000
           ----
           1110
           1001
           ----
           0110
           0000
           ----
           1100
           1001
           ----
           0100
           0000
           ----
           1000
           1001
           ----
           001
    ```
5. The remainder after division is $001$, which is the CRC.
6. Append the CRC to the original data to form the transmitted frame: $10011101001$.
    
