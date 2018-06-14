- An overview of imitation learning: https://arxiv.org/abs/1801.06503

  The writing quality of this paper is very low. There are many not-yet-defined math notations. But it clearly states the fundamental ideas in this area, and effectively leads people to dive into DAgger.

- The DAgger paper: https://www.cs.cmu.edu/~sross1/publications/Ross-AIStats11-NoRegret.pdf

  This is a must-read paper in this area.  Most part of the paper focuses on the proof of the convergence of the meta-algorithm DAgger. However, the algorithm itself is very simple.  But, to understand it, the key would be to understand "how to sample from a trained model".

  Another key point out of the paper is that how to represent a *policy* by a neural network.