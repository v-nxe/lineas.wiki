# Adding custom types

If you want your matrix to contain a custom type, you need to implement a couple of traits:
- `Debug`
- `Copy`

If you want to do anything meaningful with the matrix, you'll then need to implement [`ValueFrom<isize>`](https://docs.rs/conv/latest/conv/trait.ValueFrom.html) for your type which comes from the [`conv`](https://crates.io/crates/conv) crate.

All the other traits that you'll need if you want to use everything are:
- [`Abs`](#) from this crate
- [`Pow`](#) from this crate
- [`Epsilon`](#) from this crate
- `Clone`
- `PartialEq`
- `Mul`<sup>1</sup>
- `Add`<sup>1</sup>
- `Neg`<sup>1</sup>

> <sup>1</sup> Make sure that for these implementations `Self::Output = Self`