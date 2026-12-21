---
title: "Upstreaming C23 Math Functions to FreeBSD's libm"
description: "Five merged commits to FreeBSD's libm: the C23 fmaximum/fminimum family, IEEE 754 edge cases, ATF tests, and what I shipped before withdrawing from GSoC."
pubDate: 2026-12-21T12:00:00+01:00
draft: false
tags:
  - "C"
  - "FreeBSD"
  - "Numerics"
  - "Floating-Point"
  - "IEEE 754"
  - "Open Source"
  - "GSoC"
---

This is the technical write-up of my contributions to FreeBSD's math library,
`lib/msun`. I started them as a proof of concept for a Google Summer of Code
application to implement the missing C23 math functions. I later withdrew the
application, but the patches I sent before that are merged: four function
families, 24 functions in total, with man pages and tests.

| Date       | Commit                                                                                               | Scope                                      | Review                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------- |
| 2026-03-31 | [`e55db843`](https://github.com/freebsd/freebsd-src/commit/e55db843ef45a8788f69e110d97210fb3968b92f) | `fmaximum`/`fminimum` family               | [D55834](https://reviews.freebsd.org/D55834)                          |
| 2026-04-11 | [`4e30c129`](https://github.com/freebsd/freebsd-src/commit/4e30c12973c73539bef01be3870a90b6346141e8) | `fmaximum_mag` and `fmaximum_num` families | [D56236](https://reviews.freebsd.org/D56236)                          |
| 2026-04-21 | [`f6e1f27e`](https://github.com/freebsd/freebsd-src/commit/f6e1f27e9f005447e88a9b37df8a75751b1e0c3a) | Manual NaN checks → `isnan()`              | [PR 294692](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=294692) |
| 2026-04-21 | [`f62d826a`](https://github.com/freebsd/freebsd-src/commit/f62d826a6f5b9022b0cedfe22a698998ad9cb7f4) | `fmaximum_mag_num` family                  | [PR 294719](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=294719) |
| 2026-04-27 | [`7c20e155`](https://github.com/freebsd/freebsd-src/commit/7c20e15592a07ea457cacb0d6706948815c8420e) | Ternary force-exception trick → `volatile` | [PR 294719](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=294719) |

## Why these functions

`lib/msun` is FreeBSD's system math library. It already had C99's `fmax` and
`fmin`, which behave like IEEE 754-2008's `maxNum`/`minNum`: a quiet NaN
argument is ignored and the number is returned. IEEE 754-2019 dropped those
operations, because with a signaling NaN they return a NaN instead, which makes
them non-associative. It replaced them with eight new ones, and C23
([N3220](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf)) exposes
them as the `fmaximum`/`fminimum` families. Compilers already know about them,
and code written against C23 expects libm to provide them.

The hard part was implementing this behavior inside an existing codebase. The
project did not require new algorithms, but rather finding the best way to get
bit-exact behavior.

## The functions

```c
fmax(NAN, 1.0);          /* 1.0: C99 ignores the NaN            */
fmaximum(NAN, 1.0);      /* NaN: C23 propagates it              */
fmaximum_num(NAN, 1.0);  /* 1.0: prefers the number             */
fmaximum_mag(-3.0, 2.0); /* -3.0: compares |x| and |y|          */
fminimum(-0.0, +0.0);    /* -0.0: -0 is defined as less than +0 */
```

| Family             | Compares         | One NaN    | Both NaN  | Signaling NaN       |
| ------------------ | ---------------- | ---------- | --------- | ------------------- |
| `fmaximum`         | values           | NaN        | NaN       | no exception        |
| `fmaximum_mag`     | `\|x\|`, `\|y\|` | NaN        | NaN       | no exception        |
| `fmaximum_num`     | values           | the number | quiet NaN | raises `FE_INVALID` |
| `fmaximum_mag_num` | `\|x\|`, `\|y\|` | the number | quiet NaN | raises `FE_INVALID` |

Each has a minimum counterpart and `double`, `float` and `long double` versions:
six symbols per family. All of them treat `+0.0` as larger than `-0.0`, and the
`_mag` variants fall back to the non-`_mag` function when the magnitudes are
equal, so `fmaximum_mag(-2.0, 2.0)` is `2.0`.

This is `fmaximum` as first merged:

```c
double
fmaximum(double x, double y)
{
	union IEEEd2bits u[2];

	u[0].d = x;
	u[1].d = y;

	/* Handle NaN according to ISO/IEC 60559. NaN argument -> NaN return */
	if ((u[0].bits.exp == 2047 && (u[0].bits.manh | u[0].bits.manl) != 0) ||
	    (u[1].bits.exp == 2047 && (u[1].bits.manh | u[1].bits.manl) != 0))
		return (NAN);

	/* Handle comparisons of signed zeroes. */
	if (u[0].bits.sign != u[1].bits.sign)
		return (u[u[0].bits.sign].d);

	return (x > y ? x : y);
}
```

The first interesting thing here is **type punning**. `IEEEd2bits`, from
`fpmath.h`, is a union the size of a `double`. `u[0].d = x;` copies the bits of
`x` into the union, and the bit-fields then expose its sign, exponent and
mantissa. This gives bit-level access without shifts and masks, which are harder
to read. It is also portable: `fpmath.h` defines the union per architecture, so
the field layout matches each platform's endianness.

With it, checking for a NaN (all-ones exponent, non-zero mantissa) or for
different signs is a couple of field comparisons.

## Fitting into libm

I wrote the first commit by copying `s_fmax.c`, and most of what I needed to
know was in that file and its neighbors:

- **Plumbing:** each function needs its source in the `Makefile`, its prototype
  in `math.h` under `__ISO_C_VISIBLE >= 2023`, a symbol in a new `FBSD_1.9`
  node of `Symbol.map`, and a man page with `MLINKS` for every alias.
- **Builtins:** like `fmax`, each function has a `USE_BUILTIN_*` hook so an
  architecture can switch to builtin functions later.

`long double` takes the most care, because its format depends on the
architecture. On amd64 it is the x87 80-bit extended format: a 15-bit exponent
(so the NaN exponent is 32767, not 2047) and a 64-bit mantissa whose top bit is
an explicit integer bit, set for every normal number and for infinity. If the
NaN check left that bit in, an infinity would have a non-zero mantissa and look
like a NaN, so `s_fmaximuml.c` clears it with `mask_nbit_l()` first.

On arm64 (AArch64), `long double` is IEEE 754 binary128 (quadruple precision,
`LDBL_MANT_DIG == 113`), implemented in software. It also has a 15-bit
exponent, so the 32767 check is the same, but its integer bit is implicit, as
in `float` and `double`, so `mask_nbit_l()` does nothing. The same source
covers both 15-bit-exponent formats:

```c
long double
fmaximuml(long double x, long double y)
{
	union IEEEl2bits u[2];

	u[0].e = x;
	mask_nbit_l(u[0]);
	u[1].e = y;
	mask_nbit_l(u[1]);

	/* Handle NaN according to ISO/IEC 60559. NaN argument -> NaN return */
	if ((u[0].bits.exp == 32767 && (u[0].bits.manh | u[0].bits.manl) != 0) ||
	    (u[1].bits.exp == 32767 && (u[1].bits.manh | u[1].bits.manl) != 0))
		return (NAN);

	/* Handle comparisons of signed zeroes. */
	if (u[0].bits.sign != u[1].bits.sign)
		return (u[0].bits.sign ? y : x);

	return (x > y ? x : y);
}
```

On 32-bit ARM (armv7), `long double` is the same binary64 format as `double`
(`LDBL_MANT_DIG == 53`). On architectures like that, the file is not built.
Instead, `s_fmaximum.c` exports the `double` function under the `l` name too:

```c
#if (LDBL_MANT_DIG == 53)
__weak_reference(fmaximum, fmaximuml);
#endif
```

## The NaN cases

There are two kinds of NaN. A NaN has an all-ones exponent and a non-zero
mantissa, and the top mantissa bit says which kind it is:

- A **quiet NaN** (qNaN, top bit 1) is what `NAN` and `0.0 / 0.0` give.
  Arithmetic on it returns a quiet NaN and raises no exception.
- A **signaling NaN** (sNaN, top bit 0) never comes out of arithmetic. Software
  creates it on purpose, for example with `__builtin_nans("")`, to mark invalid
  or uninitialized data. Any arithmetic on it raises `FE_INVALID` and returns a
  quiet NaN.

The plain and `_mag` families return a quiet NaN for either kind and raise
nothing. The `_num` families have to tell them apart:

| `x`, `y`           | Result       | Exception     |
| ------------------ | ------------ | ------------- |
| number, qNaN       | the number   | none          |
| number, sNaN       | the number   | `FE_INVALID`  |
| qNaN, qNaN         | a qNaN       | none          |
| sNaN and any NaN   | a qNaN       | `FE_INVALID`  |

We do not need to check the kind of NaN by hand. Evaluating `x + y` lets the
FPU do it: the sum is a qNaN, and `FE_INVALID` is raised only if an argument is
an sNaN. When both arguments are NaN, `x + y` is also the return value. When
only one is NaN, the sum is computed only for its effect on the flags, and the
function returns the number.

My first version implemented this with a ternary:

```c
		if (nan_x)
			return ((x + y) != 0.0 ? y : y);
		return ((x + y) != 0.0 ? x : x);
```

Both branches return the same value, so the condition does not affect the
result. A compiler that treats floating-point addition as free of side effects
can fold the ternary to `y` and delete the addition, and then no exception is
raised. Experimenting with GCC, I saw this happens with `-O2`, so the intended
behavior was lost.

After discussing it in review, we switched to a `volatile` store, which is more
readable and does not depend on what the optimizer does:

```c
		/* force_except makes sure sNaN's raise exceptions */
		volatile double force_except = x + y;
		force_except;

		if (nan_x)
			return (y);
		else
			return (x);
```

A write to a `volatile` object is an observable side effect, so the addition
has to happen.

The other cleanup, `f6e1f27e`, replaced the hand-written bit checks for NaN
with `isnan()` in all 29 max/min, `nextafter` and `nexttoward` files, including
the existing `fmax`/`fmin`. `isnan()` is shorter, works for every precision,
and compiles to a single floating-point comparison instead of extracting and
testing bit-fields.

```diff
-	if (u[0].bits.exp == 2047 && (u[0].bits.manh | u[0].bits.manl) != 0)
+	if (isnan(x))
 		return (y);
```

## Testing with ATF

All the tests are in `lib/msun/tests/fmaximum_fminimum_test.c`, based on the
existing `fmaxmin_test.c`. A macro calls each function and checks both the
result and the floating-point flags:

```c
#define	TEST(func, type, x, y, expected, rmode) do {			      \
	type __x = (x);	/* convert before we clear exceptions */	      \
	type __y = (y);							      \
	ATF_REQUIRE_EQ(0, feclearexcept(ALL_STD_EXCEPT));		      \
	long double __result = func((__x), (__y));			      \
	CHECK_FP_EXCEPTIONS_MSG(0, ALL_STD_EXCEPT,			      \
	    #func "(%.20Lg, %.20Lg) rmode%d", (x), (y), rmode);		      \
	ATF_CHECK_MSG(fpequal_cs(__result, (expected), true),		      \
	    #func "(%.20Lg, %.20Lg) rmode%d = %.20Lg, expected %.20Lg",       \
	    (x), (y), rmode, __result, (expected));			      \
} while (0)
```

The arguments are converted before clearing the flags, because narrowing a
`long double` can itself raise `FE_INEXACT`. `fpequal_cs()` distinguishes
`-0.0` from `+0.0` and treats two NaNs as equal.

There are 15 input pairs: ordinary values, neighbors one ulp apart, infinities,
NaNs, every combination of signed zeros, and `(2.0, -2.0)` to hit the magnitude
tie-break. Each pair runs in all four rounding modes, through every family and
precision, with the arguments in both orders: 2,880 checks in total. Argument
order matters because of the sign branch.

## Review

The first two commits went through Phabricator
([D55834](https://reviews.freebsd.org/D55834),
[D56236](https://reviews.freebsd.org/D56236)) and the last three through
Bugzilla ([PR 294692](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=294692),
[PR 294719](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=294719)). All five
were reviewed by fuz (Robert Clausecker) and kargl (Steve Kargl).

Besides the `volatile` and `isnan()` changes, review caught details I had
copied from the `fmax` files without adapting them. I also updated `fmax(3)` to point readers to `fmaximum_num`
and `fminimum_num`.

## GSoC and why I withdrew

My proposal, "Implementing C23 Mathematical Functions in FreeBSD libm", was a
175-hour project in four phases: min/max and classification; rounding,
conversion and next-value functions; π-scaled trigonometry, exponentials and
roots; and narrowing arithmetic. These commits cover the min/max part of
phase 1, written before the coding period.

In the end, I was accepted for a research fellowship at INSAIT, so I withdrew
my application: I no longer had enough time for a GSoC project. Still, I learned
a lot about floating-point arithmetic, contributing to open source, and working
in a large codebase.

## References

- [N3220](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf), C23 final public draft (§7.12.12, Annex F); IEEE 754-2019 §9.6.
- [`lib/msun`](https://github.com/freebsd/freebsd-src/tree/main/lib/msun) and [my commits](https://github.com/freebsd/freebsd-src/commits/main/?author=jesuscbm).
- Project card: [FreeBSD libm contributions](/projects/#freebsd-libm).
