# PackedMeasureReceipt

[配布ZIPをダウンロード](./PackedMeasureReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline netCDF packed-measurement audit and **exact repacking into a candidate file**. For numeric measurement exports with integer storage, a changed scale, offset, sentinel, or valid range can alter what a consumer sees without any change to a raw code. Conversely, raw codes can change while the physical value is identical. The order of validity checking and scaling matters.

This narrowly scoped tool compares two classic netCDF files using stable integer sample IDs, classifies missing/valid data in the packed domain first, compares the exact binary-rational physical values, and records actual SciPy enhanced-read observations. If the old valid values and missingness can be represented exactly under the candidate's packing metadata, the optional repack writes only the candidate measurement payload to a new file, preserving every other byte.

## Usage

Python 3.10+ with installed free NumPy and SciPy. No network or paid services at runtime.

~~~sh
python packed_measure_receipt.py examples/ready-mask/before.nc examples/ready-mask/after.nc > receipt.json
~~~

Optional exact repacking to a **new file**:

~~~sh
python packed_measure_receipt.py examples/ready-mask/before.nc examples/ready-mask/after.nc \
  --repack-output restored.nc > receipt.json
~~~

The default two variable names are sample_id (signed int32) and measure (packed signed int16). Override via --id-var and --measure (e.g. examples/unchanged uses key/packed). Both files must contain exactly these two fixed one-dimensional variables and one fixed dimension, but order of IDs, variable order, dimension names, and CDF version can differ. IDs are deliberately assigned by the dataset producer; no inference from measurement values. Units text must match exactly; no unit conversion.

Exit 0: no findings in the measurement scope. 2: comparison contains findings, e.g. changes, mask/rounding discrepancies or packing metadata change (even if repack ready). 3: valid comparison but explicitly requested repack withheld. 1: malformed/unsupported input, mismatched units or I/O/request error, stderr only. Parser argument errors can return 2 with no report. Inputs never change, existing output paths are refused. This is not file-byte equality or full netCDF semantic comparison; other allowed layout/global metadata can differ independently.

## Meaning of the evidence

Required attributes:
- _FillValue: one signed int16 code outside valid_range
- valid_range: two signed int16 inclusive endpoints
- missing_value: optional distinct scalar or vector of up to 16 signed int16 codes, also outside the explicit valid range
- scale_factor and add_offset: scalar binary64 netCDF double values, nonzero finite scale (positive or negative), finite offset
- units: ASCII string; optional long_name.

In this limited CF-style packing model, classify raw codes by sentinel/missing/range before scaling. Invalid samples have no physical value; the receipt lists every applicable cause. For each valid sample the exact value is raw * scale_factor + add_offset interpreted as rational arithmetic on the **actual binary64 attribute values stored in the CDF**, not guessed decimal quantities. Provide rational numerator/denominator, nearest binary64 hex, and actual SciPy maskandscale=True mask/value hex. The latter may have a different mask or independent multiplication/addition rounding. It is not the authority for the model. Two distinct rational values can even map to the same binary64 value.

Report includes file hashes, CDF version, dimension, ID order, packing metadata, raw measurement payload offsets, row position, raw code, validity/reasons, exact physical value, actual SciPy observation, per-row differences and exact deltas. Distinguish changed validity, missing reason, equal physical value despite changed raw code, changed physical value despite same code, rounded-float collision, and native disagreements. Report contains data values; keep local and use only appropriately authorized non-sensitive inputs.

## Exact repacking

All IDs must be present in both files; restore old CF-style physical value and validity in the candidate's ID order with candidate attributes. Compute the exact target packed integer (old exact physical - candidate offset) / candidate scale using rational arithmetic. No rounding, clipping, interpolation, or replacement of an unrepresentable valid value. Hold the entire output if any target valid value is not integral, outside signed int16, outside candidate valid range or a missing code. Old invalid samples are canonicalized to the candidate _FillValue (the missing *state*, not the original missing code/reason, is preserved).

Modify precisely the candidate's contiguous measurement value bytes (two bytes per sample). Candidate header, all metadata, ID coordinate, order, other data bytes, padding and layout remain byte-identical. Reparse the proposed complete file using both the bounded parser and native SciPy; verify candidate packing and ID order, exact prior rational values and validity. Require actual SciPy mask consistency on all output rows and exact native binary64 bit pattern for each old valid value, even if the same rational can round differently under candidate scale/offset operations. Any failed check withholds the whole output. A previously CF-invalid sample that SciPy had exposed is intentionally masked after missing-state canonicalization. The report gives changed packed count, canonicalized missing count, byte interval, SHA-256 and outside-payload identity.

This output is an exact packing restoration proof within the stated model and verified SciPy route, not compatibility certification for all software.

## Supported files

CDF-1 and CDF-2 classic netCDF only, no unlimited/record variable, one fixed dimension of 1..10,000 samples, two variables (sign-int32 IDs without attributes and sign-int16 packed measure). ASCII simple names, typed metadata above only; optional global ASCII Conventions/title, optional measure long_name. Other metadata including _Unsigned, implicit/default validity range, valid_min/valid_max in place of valid_range, actual_range, units conversion, additional coordinate/variables, groups, netCDF4/HDF5, CDF-5, multidimensional arrays, compressors, complex types, remote URLs, arbitrary missing-data rules unsupported. No complete CF conformance claim. Bounds: 4 MiB per file, explicit 1..10,000 dimension, scale magnitude 1e-100..1e100, offset magnitude <=1e100, bounded headers/names/attributes. Parser checks headers, big-endian types, aligned padded lengths, offsets, nonoverlap, zero reserved gaps and exact end-of-data; some valid but more general layouts are refused. Input bytes are preflighted before native SciPy. No filesystem or network data beyond the selected files.

## Concrete difference and primary references

CF §2.5.1 and §8.1 distinguish packed-domain missingness, explicit valid range, and scale/offset; Unidata NUG defines attribute types and CDF binary layout. SciPy netcdf_file offers maskandscale, but inspection of 1.17.0 and 1.15.3 source shows _FillValue takes precedence over missing_value and the path does not apply valid_range. The actual synthetic experiment confirms exposed out-of-range/missing codes. GDAL's multidimensional raw-mask route is distinct from a derived unscaled-view mask. Existing native libraries read/write these arrays but this tool adds a two-file ID-level audit, integer-rational proof, actual native observations, and byte-preserving exact repacking with whole-output gates. Existing portfolio DecimalScaleReceipt handled Parquet decimal precisions, WmsPixelReceipt WMS query geometry, DictQuay dictionary codes; none address this bounded classic netCDF packing workflow. Portfolio netCDF/packed-scale keyword search returned no exact match; global novelty and demand unproven.

Primary sources:
- [CF 1.13 §2.5.1, §8.1](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.13/cf-conventions.html)
- [netCDF C attribute conventions](https://docs.unidata.ucar.edu/netcdf-c/current/attribute_conventions.html)
- [NUG classic file format](https://docs.unidata.ucar.edu/nug/current/file_format_specifications.html)
- [SciPy netcdf_file documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.io.netcdf_file.html)
- [SciPy 1.17.0 source](https://github.com/scipy/scipy/blob/v1.17.0/scipy/io/_netcdf.py); [1.15.3 source](https://github.com/scipy/scipy/blob/v1.15.3/scipy/io/_netcdf.py)
- [GDAL multidimensional array API](https://gdal.org/en/stable/api/gdalmdarray_cpp.html); [Python MDArray](https://gdal.org/en/stable/api/python/mdim_api.html)

### Observed native consumer differences

170 synthetic pairs / 5,478 source samples: SciPy enhanced mask disagreed with the explicit packed validity model in 1,953 samples (1,079 missing_value codes and 874 range-only invalid codes). 70 native binary64 rounding differences from exact-rational nearest rounding were observed; one planned repack was withheld because it would change the actual native valid float despite exact rational representability. 79 output files, 1,165 samples passed exact model, C library raw and SciPy checks; 418 missing rows were canonicalized.

Optional independent GDAL 3.10.3 tests on the same inputs and outputs checked 6,643 raw GetMask observations with zero differing from the model. In contrast, GetUnscaled().GetMask was different in 1,143 observations, including 178 in the checked repack outputs. Example: valid packed raw 0, scale 1, offset 1e16 was marked invalid by the unscaled-view mask in an output despite valid raw mask. The results characterize these precise routes and version, not every GDAL mask/read operation or all future versions. The production app records SciPy; GDAL is an additional test, not a dependency or output gate. For this data model consumers should preserve the raw-domain validity decision when unpacking; do not assume a freshly derived unscaled-view mask gives the same interpretation. No claim of actual instrument precision or market demand.

## Synthetic examples and verification

Examples: ready-mask, same-physical, nonintegral, range-hold, id-hold, all-invalid, negative-scale, binary64-collision, native-rounding-hold, unchanged. The reports are actual CLI outputs, with repacked .nc when ready. All data and IDs are artificial.

~~~sh
python -B tests/fixtures.py
python -B tests/oracle.py
python -B tests/guards.py
python -B tests/native_scipy_writer.py
# optional installed GDAL Python bindings:
python -B tests/native_gdal.py
~~~

Tests additionally require the installed native netCDF C library (ctypes, used to create/verify synthetic CDF-1 and CDF-2 inputs and outputs); it is not a production dependency. The separate oracle uses integer numerators/denominators, manually reduced with gcd, independent of the app's Fraction arithmetic, and independently defined raw sentinel/range rules. Actual SciPy raw/enhanced reads and actual netCDF C reads verify values, types and metadata. Separate actual SciPy writer test creates 48 classic files checked by C and the app, including odd/even row counts and variable order. Optional GDAL test exercises raw mask, raw arrays, actual unscaled values/mask and output data. Tests never use user measurement files. Results under verification/ show the two tested Python/SciPy environments, plus optional GDAL on system Python. Other implementations/OS, real measurement data, unsupported structures, full CF validation and commercial demand remain unverified.

MIT license.
