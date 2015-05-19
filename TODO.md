Done:
* Elastic deformations (on the run)
* Interpolation rotations (on the run)
* Gaussian noise term (on the run)
* Combined membrane/synapse network

To do:
* Double network and combinations
    + First pass might be just trying to predict both labels (membrane & synapse) from the last layer.  In particular, how does this affect membrane accuracy?
* Two-layer network (predict membranes, then fix them) as in the Hinton paper.

Testing (with VI):
* Different window sizes 
* TVR/Overlapping windows
* Elastic Distortion
* Combined membrane/synapse network
* Evaluation plots like Figure 6 of http://arxiv.org/pdf/1303.7186v1.pdf , but with increasing watershed seed radius.