These are just my personal notes, take no notice of them :)

## Issues

The PhpcrTestCase looks quite scary. Why have this mix of mocks, real classes and an actual persitence backend? Why not just simply instantiate an AppKernel?

This would save lots of time whilst also providing integration tests.

Actual Unit tests would be in a separate class.