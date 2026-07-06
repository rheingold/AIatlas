# Prompt Processing

The whole prompt is processed once. Every token computes Q,K,V. K and V are cached. This stage is quadratic in prompt length and typically drives peak GPU power.
