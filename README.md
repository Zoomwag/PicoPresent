![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)


# PicoPresent

### A Verilog implementation of the PRESENT-80 block cipher

**Project:** PicoPresent  

**Language:** Verilog  
**Target:** GF180MCU ASIC

# Reviewrs

the resason it is 2 repos is becasuse we didnt want to mess of the compliataion of each one
**William's_Repo_(Reviewers look here!):** https://github.com/WilliD123/Williams-PicoPresent

[ASIC demo ↗](https://gds-viewer.tinytapeout.com/?pdk=gf180mcuD&model=https%3A%2F%2Fzoomwag.github.io%2FPicoPresent%2F%2Ftinytapeout.oas)

Explore the PicoPresent layout in the Tiny Tapeout GDS viewer.

## ASIC layout

![Full-chip render of the PicoPresent ASIC layout](images/asic-layout-full.webp)

*Full-chip view of the PicoPresent ASIC layout.*

![Alternative render of the PicoPresent ASIC layout](images/asic-layout-alternative.webp)

*Alternative view showing the dense routing and cell structure.*

---

## Introduction

I was given an amazing opportunity by Hack Club to have my very own ASIC manufactured on the afer.space GF180MCU Run 3 MPW (multi-project wafer) from DeepAI. When I first heard this, I was overjoyed. In the past, I had dipped my toes into RTL design by making a simple CPU, but now I had been given a chance to make it actually work in real life.

Originally, I thought I wanted to make something like another CPU, but this has been done so many times. The CPU I would have designed would have been so much less powerful than anything you could buy for way cheaper. I really wanted to build something that was a lot more useful and that actually had a real-world purpose.

### Initial ideas

Some of the ideas I originally thought of were to make a CPU for an old calculator. Some problems with this, though, were that it would be very, very hard to make an interface for the screen, and it probably would not be able to do anything more than addition, subtraction and maybe some multiplication.

This was also because I was limited by the number of tiles that I could get my chip made with. This meant that I would have to limit its complexity and think a lot about how to optimise everything.

![Calculator considered as an early project idea](images/calculator-concept.webp)

*One of my first ideas was to make a small CPU for an old calculator.*

---

My second idea was a cryptographic accelerator. Not only did this sound so cool, but it was also genuinely useful. One good thing about it was that it would be very easy to interface with, as it could just talk to my laptop over UART. This meant that I would only need a small number of signal connections between the computer interface and the ASIC.

Another reason why a cryptographic accelerator seemed so cool was that the encryption would happen directly in hardware, rather than just being a program running on the computer. The chip would take in a block of data and process it using the encryption circuit. That seemed like a much more interesting thing to build than another basic CPU.

![Example cryptographic accelerator card](images/crypto-accelerator.webp)

*The second idea: a dedicated cryptographic accelerator.*

After looking at the options, I decided to build a hardware implementation of PRESENT-80. This gave me a proper algorithm to implement, but it was still small enough to be realistic for a tiny ASIC.

## Understanding PRESENT-80

When I was looking for an encryption algorithm to use, I stumbled upon the PRESENT encryption algorithm. It seemed like a great fit: it was lightweight and designed to work with limited hardware. The specific one I went with is the PRESENT-80 algorithm. The 80 means that the key used for encryption is 80 bits wide.

The algorithm takes a 64-bit block of data and an 80-bit key. There are 2^80 possible keys, which is a huge number. That does not automatically make any encryption algorithm unbreakable, though. The design of the cipher and the way it is implemented both matter as well.

One slightly confusing thing is the number of rounds. PRESENT has 31 full rounds, and then one final XOR with the 32nd round key. So in my code, the counter reaches 32, but the last step is not another complete S-box and permutation round.

**64-bit** Block size  
**80-bit** Key size  
**31 + 1** Rounds + final key XOR

### The algorithm

In the PRESENT-80 algorithm, there are two main parts: the encryption rounds and the key shuffler, which is usually called the key schedule.

![PRESENT-80 encryption process and key schedule overview](images/present-overview.webp)

*A simplified overview of the encryption path and the separate key schedule.*

On the right, we can see a simplified overview of the key shuffler, and on the left, we can see the actual encryption bit. From here, you can see the overall process of how it works and how the key is used to manipulate the text.

### Add round key

The add round key layer works by performing an XOR between the output of the previous round (or the original plaintext in the first round) and the current 64-bit round key generated from the key schedule.

XOR is useful here because it is simple to build into digital logic. If the same key bits are XORed with the result again, they undo that XOR operation. The security comes from the full sequence of operations, not just this one step.

### S-box layer

This layer is a bit more complicated. It divides the 64 bits into 16 nibbles (4 bits) and then passes each one through the same S-box mapping. In each S-box, a 4-bit substitution takes place. Each nibble gets swapped with its corresponding cipher nibble (a new word I came up with).

![PRESENT S-box substitution table](images/sbox-table.webp)

*The 4-bit S-box mapping used by PRESENT.*

The reason the S-box is so powerful is that it is nonlinear. It does not just add or XOR a fixed value. The output depends on the input through the substitution table, which helps make the relationship between the input and output much harder to predict.

### pLayer

This is probably the most complex layer, as it basically passes all of the data through a bit permutation, in which the positions of the bits are swapped around. The positions to which these bits are moved are decided by this table:

![PRESENT bit permutation table](images/permutation-table.webp)

*The permutation table used by the pLayer.*

The reason there needs to be another layer after the S-box is that the substitution alone does not provide enough diffusion across the whole 64-bit block. The S-boxes work on groups of 4 bits, while the pLayer spreads those bits into different positions. This means that later rounds can mix their effects together.

One important thing to note is that the leftmost bit is mapped to itself, as is the rightmost bit.

![Visualisation of the PRESENT permutation layer](images/permutation-layer.webp)

*This image shows how the permutation connects the bit positions between layers.*

### Key scheduling process

The PRESENT cipher has an 80-bit key. For each round, a 64-bit round key is taken from the 80-bit key register. In every round, the leftmost 64 bits of the key register are used.

To create the next version of the key register, the design does three things:

1. The full 80-bit register is rotated 61 bits to the left.
2. The leftmost 4 bits are passed through the PRESENT S-box.
3. Bits 19 down to 15 are XORed with the current round counter, which represents the number of the current round.

The new 80-bit value is then ready for the next round. This happens alongside the encryption process, so each round gets the correct round key.

## System architecture

I split the project into a few smaller modules rather than trying to write the whole thing as one massive block of Verilog. This makes it much easier to understand what each part is doing and means I can work on the encryption core separately from the UART interface.

1. **Computer** — Sends the key and plaintext over UART
2. **USB-to-UART adapter** — Converts the computer's USB connection to serial signals
3. **PicoPresent ASIC** — UART RX → controller → PRESENT-80 core → UART TX
4. **Computer** — Receives the 64-bit ciphertext

### Main components

| Component | What it does |
| --- | --- |
| `cypher` | Controls the 31 full rounds and the final XOR with the last round key. |
| `cypher_round` | Performs the add-round-key, S-box and pLayer operations for one full round. |
| `key_manipulater` | Creates the next 80-bit key state and provides the current 64-bit round key. |
| `uart_rx` | Receives serial bytes from the computer. |
| `uart_tx` | Sends the ciphertext bytes back to the computer. |
| `top` | Connects the UART modules to the cipher and controls the full transaction. |
| `tt_um_zoomwag_picopresent` | Connects the design to the Tiny Tapeout-style chip pins. |

### Why I made it iterative

One important thing about the encryption core is that it is iterative. Instead of making 31 separate copies of the full encryption round, I made one round of logic and reused it. The output goes back into the registers, the key is updated, and then the next clock cycle runs the same round logic again.

This means the encryption takes more clock cycles, but it avoids having to duplicate the whole round circuit many times. For a small ASIC where the number of tiles is limited, that is a useful trade-off.

## Hardware implementation

This is where the actual Verilog starts to bring everything together. I tried to split the design into smaller sections, so I could understand each bit on its own before connecting everything up.

### The main loop

This part of the code basically sets up the algorithm to go through the loop. It loads the starting key and plaintext, runs the 31 full rounds and then performs the final XOR with the 32nd round key.

**Clocked control logic**

```verilog
always @(posedge clk) begin
    if (reset) begin
        key_register <= 80'd0;
        text_register <= 64'd0;
        cypher_text <= 64'd0;
        current_round <= 6'd0;
        busy <= 1'b0;
        done <= 1'b0;
    end else begin
        done <= 1'b0;
        if (!busy) begin
            if (start) begin
                key_register <= current_key;
                text_register <= current_text;
                current_round <= 6'd1;
                cypher_text <= 64'd0;
                busy <= 1'b1;
            end
        end else begin
            if (current_round <= 6'd31) begin
                text_register <= next_text;
                key_register <= next_key;
                current_round <= current_round + 6'd1;
            end else if (current_round == 6'd32) begin
                cypher_text <= text_register ^ round_key;
                done <= 1'b1;
                busy <= 1'b0;
            end else begin
                busy <= 1'b0;
            end
        end
    end
end
```

At the top, you can see it starts with:

**Clock edge**

```verilog
always @(posedge clk) begin
```

This means that the block runs when the clock has a rising edge. It is what keeps the registers in sync, so the encryption moves forward in a controlled way instead of changing whenever an input happens to change.

**Reset values**

```verilog
if (reset) begin
    key_register <= 80'd0;
    text_register <= 64'd0;
    cypher_text <= 64'd0;
    current_round <= 6'd0;
    busy <= 1'b0;
    done <= 1'b0;
end
```

This part sets all of the registers to their default values so that they do not start with unknown bits. One thing you may notice is that when I assign their values, I use `<=` instead of the usual `=`. This is the non-blocking assignment operator, which is normally used for clocked registers. It means the register updates are scheduled together on the clock edge, rather than each assignment changing the value immediately as the block is being evaluated.

Another strange thing that you will notice is that when I assign the numbers, I do not just use a number. In Verilog, you write them in a special way. First, the number at the start is the width, or the amount of bits in the number. Next comes the letter showing which number format I am using:

- `4'b0101` is a 4-bit binary value, which is the number 5.
- `4'd5` is a 4-bit decimal (denary) value.
- `4'h5` is a 4-bit hexadecimal value.

### The round counter and final XOR

The counter checks whether the design is still on one of the 31 full rounds. If it is, it saves the next text value, updates the key and increases the counter. Once the counter reaches 32, it does something different: it XORs the current text with the final round key and sets `done` high.

**The full rounds**

```verilog
if (current_round <= 6'd31) begin
    text_register <= next_text;
    key_register <= next_key;
    current_round <= current_round + 6'd1;
end
```

**Final key XOR**

```verilog
else if (current_round == 6'd32) begin
    cypher_text <= text_register ^ round_key;
    done <= 1'b1;
    busy <= 1'b0;
end
```

### Setting up the registers

Now we are moving on to setting up all of the necessary registers for the encryption to take place. If you look closely, you will see one thing that looks slightly different from the rest:

**S-box input array**

```verilog
reg [3:0] s_box_input [0:15];
```

This part is basically an array. It comes in very handy later for the S-box, as it lets me store the 16 nibbles separately while I work through the substitution.

### The encryption logic

Now we are beginning to move on to the fun stuff: the actual encryption code.

**Add round key**

```verilog
add_round_key_done = current_text ^ current_key;
```

This is probably the simplest part in the entire code. I wonder what it could do... hmmm. (If you did not get it, it just XORs the current key with the current text. It is the add round key layer.)

### The S-box in Verilog

Here we reunite with the S-box layer once again, now in code form. If you remember, we can see the use of the array again. This code is rather self-explanatory, as it basically swaps each nibble with another nibble using the substitution table.

**S-box substitution loop**

```verilog
s_box_output = 64'd0;

for (i = 0; i < 16; i = i + 1) begin
    s_box_input[i] = add_round_key_done >> (60 - (4*i));
    s_box_value = 4'h0;

    case (s_box_input[i])
        4'h0: s_box_value = 4'hC;
        4'h1: s_box_value = 4'h5;
        4'h2: s_box_value = 4'h6;
        4'h3: s_box_value = 4'hB;
        4'h4: s_box_value = 4'h9;
        4'h5: s_box_value = 4'h0;
        4'h6: s_box_value = 4'hA;
        4'h7: s_box_value = 4'hD;
        4'h8: s_box_value = 4'h3;
        4'h9: s_box_value = 4'hE;
        4'hA: s_box_value = 4'hF;
        4'hB: s_box_value = 4'h8;
        4'hC: s_box_value = 4'h4;
        4'hD: s_box_value = 4'h7;
        4'hE: s_box_value = 4'h1;
        4'hF: s_box_value = 4'h2;
        default: s_box_value = 4'h0;
    endcase

    s_box_output = s_box_output |
                   ({60'd0, s_box_value} << (60 - (4*i)));
end
```

The shift is used to pick out the nibble that I want. The array entry is only 4 bits wide, so the value that comes out of the shift is reduced to the nibble in that position. After the S-box has changed it, I shift it back into its original position and OR it into the full 64-bit result.

### The pLayer in Verilog

Once the S-box has finished, the pLayer moves the bits into their new positions. In the code, I start with a 64-bit value of zero and then loop through the first 63 bits. Each bit is placed at its new position using the PRESENT permutation formula. Bit 63 is copied straight across because it maps to itself.

**Bit permutation**

```verilog
p_layer_output = 64'd0;

for (j = 0; j < 63; j = j + 1) begin
    p_layer_output[(16*j) % 63] = s_box_output[j];
end

p_layer_output[63] = s_box_output[63];
next_text = p_layer_output;
```

### The key manipulator

The key manipulator is a separate module so that the main encryption round does not have to worry about changing the 80-bit key itself. It first rotates the register, then substitutes the top nibble, then XORs the round counter into the correct five bits.

**Key schedule operations**

```verilog
assign rotated_key = {key_in[18:0], key_in[79:19]};

// The top nibble goes through the same PRESENT S-box.
assign s_box_key = {s_box_out, rotated_key[75:0]};

assign key_out = {
    s_box_key[79:20],
    (s_box_key[19:15] ^ round_counter),
    s_box_key[14:0]
};

// The current 64-bit round key.
assign round_key = key_in[79:16];
```

One thing I like about this is that the key schedule is not a completely separate process that has to run before the encryption. It is connected to the core, so the next key is ready to be stored as the current round finishes.

<details>
<summary>View the complete PRESENT-80 Verilog core (PicoPresent.v)</summary>

```verilog
module cypher(
    clk,
    reset,
    start,
    current_key,
    current_text,
    cypher_text,
    current_round,
    done
);

// This is the clock used to time the rounds.
    input clk;

    input reset;
    input start;

    // This is the key that has undergone the changes.
    input [79:0] current_key;

    // This is the current 64-bit input waiting to be encrypted.
    input [63:0] current_text;

    // This is the encrypted text that has gone through the 32 rounds of encryption.
    output [63:0] cypher_text;
    reg [63:0] cypher_text;

    // This is the current encryption round number, so the controller knows when to feed in the next text input.
    output [5:0] current_round;
    reg [5:0] current_round;

    output done;
    reg done;


    // Counts the rounds.
    reg busy;

    // Registers for storing the current key and text.
    reg [79:0] key_register;
    reg [63:0] text_register;

    // Connects the inputs so they can be used.
    wire [79:0] next_key;
    wire [63:0] round_key;
    wire [63:0] next_text;


    // Connects the cipher round and key manipulator.
    cypher_round round_logic(
        .current_key(round_key),
        .current_text(text_register),
        .next_text(next_text)
    );

    key_manipulater key_logic(
        .key_in(key_register),
        .round_counter(current_round[4:0]),
        .key_out(next_key),
        .round_key(round_key)
    );


    // This is the main loop that performs the encryption 32 times.
    always @(posedge clk) begin

        if (reset) begin

            key_register <= 80'd0;
            text_register <= 64'd0;
            cypher_text <= 64'd0;

            current_round <= 6'd0;

            busy <= 1'b0;
            done <= 1'b0;

        end

        else begin

            // Load a new encryption when start is activated.
            done <= 1'b0;

            if (!busy) begin

                if (start) begin

                    key_register <= current_key;
                    text_register <= current_text;

                    current_round <= 6'd1;

                    cypher_text <= 64'd0;

                    busy <= 1'b1;

                end

            end

            else begin

                // The counting loop.
                if (current_round <= 6'd31) begin

                    // Store the result of the current encryption round.
                    text_register <= next_text;

                    // Update the key for the next round.
                    key_register <= next_key;

                    current_round <= current_round + 6'd1;

                end

                // Output the cipher result after it has gone through all the rounds.
                else if (current_round == 6'd32) begin

                    // Final XOR with the 32nd round key.
                    cypher_text <= text_register ^ round_key;

                    done <= 1'b1;

                    busy <= 1'b0;

                end

                else begin

                    busy <= 1'b0;

                end

            end

        end

    end

endmodule



// This module performs one complete encryption round

module cypher_round(
    current_key,
    current_text,
    next_text
);

    input [63:0] current_key;
    input [63:0] current_text;

    output [63:0] next_text;
    reg [63:0] next_text;


    // Register for the first layer.
    reg [63:0] add_round_key_done;

    // This is the S-box register. It is basically a two-dimensional register.
    // It is split so that each nibble can be changed.
    reg [3:0] s_box_input [0:15];

    // The S-box output.
    reg [63:0] s_box_output;

    // Temporary S-box value.
    reg [3:0] s_box_value;

    // This is the output from the pLayer.
    reg [63:0] p_layer_output;

    integer i;
    integer j;


    // This is the main combinational encryption logic.
    always @(current_key or current_text) begin

        // The add round key layer XORs the key and the text.
        add_round_key_done = current_text ^ current_key;

        // The S-box layer swaps each nibble with another predefined value.
        s_box_output = 64'd0;

        for(i = 0; i < 16; i = i + 1) begin

            // This splits the input into 16 nibbles.
            // A shift is used because indexed part-selects are not supported here.
            s_box_input[i] = add_round_key_done >> (60 - (4*i));

            s_box_value = 4'h0;

            case (s_box_input[i])

                // This is the S-box mapping:
                /*
                 It is essentially:
                 0 = C
                 1 = 5
                 2 = 6
                 3 = B
                 4 = 9
                 5 = 0
                 6 = A
                 7 = D
                 8 = 3
                 9 = E
                 A = F
                 B = 8
                 C = 4
                 D = 7
                 E = 1
                 F = 2
                */

                4'h0: s_box_value = 4'hC;
                4'h1: s_box_value = 4'h5;
                4'h2: s_box_value = 4'h6;
                4'h3: s_box_value = 4'hB;
                4'h4: s_box_value = 4'h9;
                4'h5: s_box_value = 4'h0;
                4'h6: s_box_value = 4'hA;
                4'h7: s_box_value = 4'hD;
                4'h8: s_box_value = 4'h3;
                4'h9: s_box_value = 4'hE;
                4'hA: s_box_value = 4'hF;
                4'hB: s_box_value = 4'h8;
                4'hC: s_box_value = 4'h4;
                4'hD: s_box_value = 4'h7;
                4'hE: s_box_value = 4'h1;
                4'hF: s_box_value = 4'h2;

                default: s_box_value = 4'h0;

            endcase

            // Put the substituted nibble back into its original position.
            s_box_output = s_box_output |
                           ({60'd0, s_box_value} << (60 - (4*i)));

        end


        // This is the pLayer calculation.

        p_layer_output = 64'd0;

        for (j = 0; j < 63; j = j + 1) begin

            // PRESENT permutation: bit j moves to bit (16*j) modulo 63.
            p_layer_output[(16*j) % 63] = s_box_output[j];

        end

        // Bit 63 remains in its original position.
        p_layer_output[63] = s_box_output[63];

        // Output of this encryption round.
        next_text = p_layer_output;

    end

endmodule



module key_manipulater(
    key_in,
    round_counter,
    key_out,
    round_key
);

    input [79:0] key_in;
    input [4:0] round_counter;

    output [79:0] key_out;
    output [63:0] round_key;

    wire [79:0] rotated_key;
    wire [79:0] s_box_key;

    reg [3:0] s_box_out;


    // Rotate the key left by 61 bits.
    assign rotated_key = {key_in[18:0], key_in[79:19]};


    // Apply the S-box to the highest nibble.
    always @(rotated_key) begin

        case (rotated_key[79:76])

            4'h0: s_box_out = 4'hC;
            4'h1: s_box_out = 4'h5;
            4'h2: s_box_out = 4'h6;
            4'h3: s_box_out = 4'hB;
            4'h4: s_box_out = 4'h9;
            4'h5: s_box_out = 4'h0;
            4'h6: s_box_out = 4'hA;
            4'h7: s_box_out = 4'hD;
            4'h8: s_box_out = 4'h3;
            4'h9: s_box_out = 4'hE;
            4'hA: s_box_out = 4'hF;
            4'hB: s_box_out = 4'h8;
            4'hC: s_box_out = 4'h4;
            4'hD: s_box_out = 4'h7;
            4'hE: s_box_out = 4'h1;
            4'hF: s_box_out = 4'h2;

            default: s_box_out = 4'h0;

        endcase

    end


    // Replace the highest nibble with the S-box output.
    assign s_box_key = {s_box_out, rotated_key[75:0]};


    // XOR the round counter into bits 19:15.
    // All other bits remain unchanged.
    assign key_out = {
        s_box_key[79:20],
        (s_box_key[19:15] ^ round_counter),
        s_box_key[14:0]
    };


    // The current 64-bit round key.
    assign round_key = key_in[79:16];

endmodule
```

</details>

### The UART and top-level controller

The encryption core on its own only has normal Verilog inputs and outputs. To make the ASIC useful from a computer, I also needed a way to send the key and plaintext into it and get the ciphertext back. This is what the UART modules and the top-level controller do.

The `top` module connects the receiver, transmitter and cipher core. It has a small state machine with states for receiving the input, starting the cipher, waiting for it to finish and then sending the output.

**Top-level input handling**

```verilog
// Receive 10 key bytes followed by 8 plaintext bytes.
RX_INPUT: begin
    if (data_valid) begin
        if (rx_count < 10) begin
            key_register <= {key_register[71:0], received_data};
        end
        else begin
            plaintext_register <= {
                plaintext_register[55:0], received_data
            };
        end

        if (rx_count == 17) begin
            rx_count <= 0;
            state <= START_CIPHER;
        end
        else begin
            rx_count <= rx_count + 1'b1;
        end
    end
end

// Wait for the cipher core to finish, then send the result.
WAIT_CIPHER: begin
    if (cipher_done) begin
        cipher_shift <= cipher_result;
        tx_count <= 0;
        state <= START_TX;
    end
end

START_TX: begin
    tx_data <= cipher_shift[63:56];
    tx_start <= 1'b1;
    state <= WAIT_TX;
end
```

The first 10 bytes are put into the 80-bit key register. The next 8 bytes are put into the 64-bit plaintext register. Once byte 18 has arrived, the controller starts the cipher and waits for the `cipher_done` signal.

### UART receiver

The receiver waits for the start bit, checks that it is still low halfway through the start bit, and then samples the eight data bits at the configured intervals. It receives the data bits least-significant bit first, which is how a normal UART byte is sent. The two synchroniser registers help bring the incoming serial signal into the clock domain of the chip.

**UART receiver synchroniser and data sampling**

```verilog
// Synchronise the incoming UART line to the FPGA/ASIC clock.
always @(posedge clk) begin
    if (reset) begin
        rx_sync1 <= 1'b1;
        rx_sync2 <= 1'b1;
    end
    else begin
        rx_sync1 <= rx;
        rx_sync2 <= rx_sync1;
    end
end

// When the start bit is detected, sample the data bits at bit intervals.
DATA: begin
    if (counter == BIT_PERIOD - 1) begin
        counter <= 0;
        shift_reg[bit_index] <= rx_sync2;
        if (bit_index == 7)
            state <= STOP;
        else
            bit_index <= bit_index + 1'b1;
    end
    else begin
        counter <= counter + 1'b1;
    end
end
```

### UART transmitter

The transmitter does the opposite. It takes one byte, sends a low start bit, sends the 8 data bits and then sends a high stop bit. The controller waits for the transmitter to finish before loading the next ciphertext byte.

**UART transmitter**

```verilog
// Start transmitting with a low start bit.
IDLE: begin
    tx <= 1'b1;
    busy <= 0;
    counter <= 0;
    if (tx_start) begin
        data_reg <= data;
        bit_index <= 0;
        tx <= 1'b0;
        busy <= 1'b1;
        state <= START;
    end
end

// Send the eight data bits, least-significant bit first.
DATA: begin
    if (counter == BIT_PERIOD - 1) begin
        counter <= 0;
        if (bit_index == 7) begin
            tx <= 1'b1;
            state <= STOP;
        end
        else begin
            bit_index <= bit_index + 1'b1;
            tx <= data_reg[bit_index + 1'b1];
        end
    end
    else begin
        counter <= counter + 1'b1;
    end
end
```

### Chip pin wrapper

The Tiny Tapeout-style wrapper connects the internal design to the actual chip pins. In this version, `ui_in[0]` is used for UART RX and `uo_out[0]` is used for UART TX. The other pins are not used by this UART-only interface.

**ASIC pin wrapper**

```verilog
module tt_um_zoomwag_picopresent (
    input  wire       clk,
    input  wire       rst_n,
    input  wire       ena,
    input  wire [7:0] ui_in,
    output wire [7:0] uo_out,
    input  wire [7:0] uio_in,
    output wire [7:0] uio_out,
    output wire [7:0] uio_oe
);
    wire uart_tx;
    wire reset = ~rst_n;

    top #(.BIT_PERIOD(25)) picopresent_top (
        .clk(clk),
        .reset(reset),
        .uart_rx_i(ui_in[0]),
        .uart_tx_o(uart_tx)
    );

    assign uo_out  = {7'b0000000, uart_tx};
    assign uio_out = 8'b00000000;
    assign uio_oe  = 8'b00000000;
endmodule
```

**View the current source files on GitHub**

- [PicoPresent.v](https://github.com/Zoomwag/PicoPresent/blob/main/src/PicoPresent.v)
- [project.v](https://github.com/Zoomwag/PicoPresent/blob/main/src/project.v)
- [top.v](https://github.com/Zoomwag/PicoPresent/blob/main/src/top.v)
- [uart_rx.v](https://github.com/Zoomwag/PicoPresent/blob/main/src/uart_rx.v)
- [uart_tx.v](https://github.com/Zoomwag/PicoPresent/blob/main/src/uart_tx.v)

## How it works

When a key and plaintext are sent from a computer to the ASIC over UART, this is what happens from beginning to end:

1. **The input is sent to the chip.** The 80-bit key is sent as 10 bytes, followed by the 64-bit plaintext as 8 bytes.
2. **The UART receiver collects the bytes.** The first 10 bytes are shifted into the key register and the next 8 bytes are shifted into the plaintext register.
3. **The controller starts the cipher.** Once all 18 bytes have arrived, the top-level state machine gives the encryption core its start signal.
4. **The PRESENT core runs.** It carries out 31 full rounds, updating the text and key registers each cycle, then performs the final XOR with K32.
5. **The UART transmitter sends the result.** The 64-bit ciphertext is sent back as 8 bytes, starting with the most-significant byte.
6. **The computer receives the ciphertext.** The host receives the 8 returned bytes. The encryption itself has already happened inside the ASIC.

> The main idea is that the computer does not do the encryption itself. It only sends the key and plaintext, then receives the answer. The PRESENT operations happen inside the Verilog hardware.

## Testing & verification

Testing is important for this project because a circuit can look correct in Verilog but still have a mistake in the bit order, key schedule or UART connection. I need to check the actual encryption result, not just whether the code compiles.

### What needs checking

I have kept the test cases focused on the parts that could most easily go wrong. The important thing is to run the complete design, compare the returned ciphertext with the expected value and keep the actual results, rather than claiming a test has passed before I have evidence for it.

| Test | What it checks | Status to record |
| --- | --- | --- |
| Known-answer vector | Checks the cipher against a published PRESENT-80 example. | Record the expected and actual ciphertext. |
| All-zero and all-one inputs | Checks extreme values across the key and plaintext. | Run the cases and record whether they match. |
| Alternating and single-bit patterns | Helps reveal bit-order and permutation mistakes. | Run the cases and record whether they match. |
| UART byte order | Checks that 10 key bytes and 8 plaintext bytes are received in the correct order, and that 8 ciphertext bytes are returned. | Record the end-to-end result. |
| Physical chip test | Checks communication through an external USB-to-UART adapter. | Add the measured result once the chip has been tested. |


## Getting it ready for the chip

The project is designed around a 50 MHz clock and the current project configuration lists a 1 × 2 tile allocation. The top-level wrapper connects the internal UART design to the chip's input and output pins.

Only one input pin and one output pin are used for the serial connection. The other general-purpose pins are left unused by this version of the design. The wrapper also converts the active-low reset pin into the active-high reset used by the internal modules.

| Chip signal | Use |
| --- | --- |
| `ui_in[0]` | UART RX — data coming into PicoPresent. |
| `uo_out[0]` | UART TX — ciphertext data leaving PicoPresent. |
| `clk` | 50 MHz design clock. |
| `rst_n` | Active-low external reset. |
| `uio` | Not used for this UART-only interface. |

The reason I wanted to keep the interface simple is that I do not need a screen, buttons or a complicated input system on the ASIC. The computer handles the user interface, while the chip just receives bytes, encrypts them and sends bytes back.

The manufacturing target for the project is the afer.space GF180MCU Run 3 MPW from DeepAI. The useful next step is to collect the final build information and, once hardware is available, measure the real chip rather than guessing its speed or power use.

## Challenges & improvements

### Things I had to think about

One of the main things I had to think about was how to make the design small enough. A cryptographic algorithm can have quite a lot of logic in it, so I did not want to build every round as a separate block. Reusing one round of logic means the design takes more clock cycles, but it keeps the amount of duplicated hardware down.

Another part that needed a bit of thought was moving the bits around. The S-box works on 4-bit nibbles, but the pLayer works on individual bit positions across the full 64-bit block. Keeping those two ideas separate made the code easier to follow.

The UART also adds another layer to the project. It is not enough to encrypt the right value internally; the chip also has to receive the 18 bytes in the correct order and send the 8 output bytes back without losing any of them.

### What I would improve next

- Run the complete transaction through a real USB-to-UART adapter and record the result.
- Add clearer packet framing or an error check, so the controller can detect incomplete or corrupted input.
- Measure the final design's area, maximum clock speed and power rather than estimating them.

## Conclusion

PicoPresent started as an idea to make something useful with the chance to manufacture a real ASIC. Instead of making another small CPU, I decided to implement a lightweight encryption algorithm directly in Verilog.

The part I find most interesting is that the computer is only used to send the input and read the result. The actual encryption is carried out by the hardware. I still need to complete the final verification and record the results from the finished chip, but this project has given me a much better understanding of how an algorithm can be turned into an actual digital circuit.

## Project resources

These are the main source files and project notes used for this write-up. The links go directly to the Verilog modules and the project documentation.

- [ASIC demo](https://gds-viewer.tinytapeout.com/?pdk=gf180mcuD&model=https%3A%2F%2Fzoomwag.github.io%2FPicoPresent%2F%2Ftinytapeout.oas)
- [GitHub repository](https://github.com/Zoomwag/PicoPresent)
- [PRESENT core](https://github.com/Zoomwag/PicoPresent/blob/main/src/PicoPresent.v)
- [Top-level controller](https://github.com/Zoomwag/PicoPresent/blob/main/src/top.v)
- [UART receiver](https://github.com/Zoomwag/PicoPresent/blob/main/src/uart_rx.v)
- [UART transmitter](https://github.com/Zoomwag/PicoPresent/blob/main/src/uart_tx.v)
- [ASIC pin wrapper](https://github.com/Zoomwag/PicoPresent/blob/main/src/project.v)
- [Project notes](https://github.com/Zoomwag/PicoPresent/blob/main/docs/info.md)




