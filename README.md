# LDPC-Coded-Ghost-Imaging
A demo of LDPC-Coded-Ghost-Imaging

Set 's1_9V_64' as an example,
s1: means first-time experience; the following are repeated experiences.
9V： stands for the power of the laser
64： coding degree


'readSIG2.m' is used to read raw data signal， which would be a 4995*2048 matrix，4995 means the sampling points in a single pulse，2048 means pulses (patterns）

 Main processing code is 'Main.m'.

 'LDPCcode_X.m' are the styles of the LDPC code in different degrees.

Implementation Logic
1. Matrix Generation: The LDPC systematic generator matrix $G = [I | P]$ is reshaped into 2D illumination patterns.
2. Modulation: These patterns are projected via DMD to sample the object.
3. Decoding (BP Algorithm): The received bucket signals are treated as noisy codewords, and the Belief Propagation (BP) algorithm is used to iteratively recover the binary image.
