These are just my personal notes, take no notice of them :)

## Proposals

### Towards regression testing

- Switch to single repository
  - i.e. sulu/sulu to contain core bundles
- Add behat functionality to TestBundle
- Move bootstrapping code to TestBundle
- Introduce behat tests
- Docker PR builder

## Issues

The PhpcrTestCase looks quite scary. Why have this mix of mocks, real classes and an actual persitence backend? Why not just simply instantiate an AppKernel?

This would save lots of time whilst also providing integration tests.

Actual Unit tests would be in a separate class.