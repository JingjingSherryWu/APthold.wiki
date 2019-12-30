Welcome to the APthold wiki!

Sekerli M et al., 2004 (PMID: 15376515) described and compared seven methods of finding the action potential (AP) threshold. The authors concluded that Methods II, VI, and VII were the best methods as assessed by their performance across a wide range of action potential shapes and the fact that they are nonparametric.
Method II — Maximum Second Derivative in the Phase Space
Method VI - Inflection point at the leading edge of the action potential (The minimum of dV/dt)
Method VII - the point of the maximum curvature

After testing several methods, we found that Method I performs the best for locating the action potential threshold of the dendritic spikes we recorded from rat the auditory nerve fiber dendrites in the current-clamp mode.
From Sekerli M et al., 2004:
"Method I assumes that the action potential threshold is the voltage where V′ shows a maximal rate of change with respect to V, i.e, the maximal slope of V′ versus V."

As illustrated in the graph below. The program first identifies a local minimum and a local maximum on the first derivate curve of the rising phase of the AP. Within the range bound by these two points, a point with maximum rate of change in the first derivate was located and the corresponding voltage was defined as the AP threshold. 
<img src="https://user-images.githubusercontent.com/42477063/71564908-46c45180-2a76-11ea-9848-b92c682d05fe.png">
<img src="https://user-images.githubusercontent.com/42477063/71564949-d964f080-2a76-11ea-8494-bd45caf6c63a.png">

For some action potentials, Methold I failed to find the action potential threshold. In these instances, Method VII is used. The maximum curvature is identified using the following equation as described in Sekerli M et al., 2004.

<img src="https://user-images.githubusercontent.com/42477063/71561676-9e979400-2a47-11ea-86f1-79fc94e5386f.png" width="300">

In the latest version, Method III is also added. 
From Sekerli M et al., 2004:
"Method III specifies the voltage threshold as the membrane potential corresponding to a positive crossing of a predetermined value of the first derivative of the membrane potential trajectory."

This program imports raw recording traces of individual spikes. Individual spikes can be identified and isolated using template- or threshold-based program, such as MiniAnalysis or Clampfit. An 8th order Bessel analog filter will be applied to the traces of individual spikes, with the cut off frequency specified by Fc.
