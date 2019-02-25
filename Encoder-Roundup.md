
## From nupic.py repository
This is a list of all of the python encoders in nupic.py.

### base.py
 * Seems more complicated than it needs to me...
 * Why is half of multEncoder's logic built into this?

### random_distributed_scalar.py
 * This should use a Hash instead of bins.  We can measure the discrepancy that occurs by chance in test cases.
    - Procedure using Hash:
```Python
for offset in range(num_on_bits):
    index = int(input_value / resolution) + offset
    output_sdr.dense[ hash(index) % output_sdr.size ] = True
```

### sdr_category.py
 * Each category is encoded by a randomly generated SDR.
 * Good, could be great with SDR tools.  ~~Instead of checking for exact duplicates, use a minimum overlap.~~ too time consuming to compute.

### scalar.py & category.py
 * These return SDRs with contiguous activations, which makes them good for visualizations and explaining basic concepts about encoders.

### adaptive_scalar.py
 * I don't understand how this works...

### delta.py, logarithm.py, date.py
 * Convenience classes

### multi.py
 * Can be replaced with SDRs.

### coordinate.py & geospatial_coordinate.py
 * Both of these can be implemented with RDSEs & Intersection.

### pass_through.py & sparse_pass_through.py
 * Part of a framework?

### scalar_space.py
 * Documentation offers features which are clearly not implemented.

## From nupic.cpp repository
We only have one C++ encoder.  It is a ScalarEncoder.

## Feature Planning
Provide the following encoders in C++ with Python bindings:
 * ScalarEncoder - Has contiguous activations
 * RDSE
 * SDR-Category
 * Random Bin  - @ctrl-z This is one of my experimental encoders which I'd like to contribute.
 * MultiEncoder - Or alternative SDR based solution
 * SDR Intersection

Provide python implementations of the following encoders, by copying from nupic.py to nupic.cpp as part of issue #216
 * Scalar
 * SDR-Category  -  Implementation must use python `hash()`.
 * delta.py, logarithm.py, date.py
