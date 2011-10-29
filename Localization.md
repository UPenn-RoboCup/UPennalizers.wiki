The problem of knowing the location of the robots on the field is handled by a probabilistic model incorporating information from visual landmarks such as goals and lines, as well as odometry information from the effectors. Recently, probabilistic models for pose estimation such as extended Kalman filters, grid-based Markov models, and Monte Carlo particle filters have been successfully deployed. Unfortunately, complex probabilistic models can be difficult to implement in real-time due to a lack of processing power on board the robots. We address this issue with a new pose estimation algorithm that incorporates a hybrid Rao-Blackwellized representation that reduces computational time, while still providing for a high level of accuracy. Our algorithm models the pose uncertainty as a distribution over a discrete set of heading angles and continuous translational coordinates. The distribution over poses _(x, y, &theta;)_, where _(x, y)_ are the two-dimensional translational coordinates of the robot on the field, and _&theta;_ is the heading angle, is first generically decomposed into the product:

<p align="center"><i>
P(x, y, &theta;)   =   P(&theta;) * P(x, y | &theta;)   =   &Sigma;<sub>i</sub><sup>n</sup>{ P(&theta;<sub>i</sub> ) * P(x, y | &theta;<sub>i</sub> ) }
</i></p>

We model the distribution as a discrete set of weighted samples, and the conditional likelihood as simple two-dimensional Gaussians. This approach has the advantage of combining discrete Markov updates for the heading angle with Kalman filter updates for the translational degrees of freedom.

When the algorithm is implemented on the robots, they are able to quickly incorporate visual landmarks and motion information to consistently estimate both the heading angle and translational coordinates on the field. Even after the robots are lifted (kidnapped) by the referees, they are able to quickly re-localize their positions when they see new visual cues.

Useful Links:

* [Particle Filter](http://en.wikipedia.org/wiki/Particle_filter)
* [Rao Blackwell Theroem](http://en.wikipedia.org/wiki/Rao%E2%80%93Blackwell_theorem)
