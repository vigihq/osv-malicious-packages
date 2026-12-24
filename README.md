# Vigilance Malicious Packages (OSV Feed)

Confirmed malicious open-source package reports in [OSV](https://ossf.github.io/osv-schema/) JSON format published by **Vigilance** (**Phended Security Inc.**, [vigihq.com](https://vigihq.com)).

## Scope and Verification Standard

- **Detection:** Continuous package monitoring across PyPI, npm, Packagist, Go, crates.io, NuGet, RubyGems, and Open VSX via Vigilance Cloud Scanner.
- **Verification:** Every report in this repository is inspected inside an isolated, read-only container with dropped capabilities before publication. No unreviewed automated guesses are published here.
- **Coordinated disclosure:** Packages actively targeting a specific platform, mirror, or hijacked maintainer are withheld from public listing until affected defenders and upstream registries are notified.
- **Public write-ups:** Detailed technical records live at [vigihq.com/attacks](https://vigihq.com/attacks) and [vigihq.com/blog?type=advisory](https://vigihq.com/blog?type=advisory).

## Layout

Reports live under `osv/<ecosystem>/<package>.json` in OSV 1.7.4 format, validated directly against `ossf/malicious-packages` (`cmd/ingest`):

```text
osv/
  npm/
  packagist/
  pypi/
```

## No Warranty & Corrections

Reports in this repository are provided as-is in good faith for defensive security research, without warranty of any kind (see [LICENSE](./LICENSE), Section 4).
For corrections, false positive reports, or maintainer inquiries, email `research@vigihq.com` with the package name and version.

## Contact

- Security research and feed operations: `research@vigihq.com`
- Website: [https://vigihq.com](https://vigihq.com)

## License

All OSV reports in this repository are dedicated to the public domain under [CC0 1.0 Universal](./LICENSE) ([creativecommons.org/publicdomain/zero/1.0](https://creativecommons.org/publicdomain/zero/1.0/)) for unrestricted consumption by OpenSSF, OSV, and ecosystem defenders.
