Proposed features for v2:

1. [New API proposal](https://github.com/assaabloy-ppi/binson-php/wiki/New-API-proposal)
2. Declare BinsonSerializable intefrace. It will allow any custom class which implements this interface to be serializable with binson_encode().
3. Limitation options same as in binson-java support
4. Immutable `Binson` object
5. Optional exception propagation in `binson_encode()` and `binson_decode()`
