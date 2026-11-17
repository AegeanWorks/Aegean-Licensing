# Codebase Map & Symbol Catalog 🗺️

> **AUTO-GENERATED & VERIFIED BY `scripts/update_knowledge_base.py`**
> This document catalogues Python modules, classes, and exported functions. See Map Coverage for any stack it does not index.

---

## 📊 Codebase Metrics
- **Total Python Modules**: `25`
- **Total Classes**: `29`
- **Total Top-Level Functions**: `45`
- **Total Class Methods**: `160`
- **Total Source Lines**: `3257`

## 🧭 Map Coverage
- **Indexed**: python (`25` module(s))
- **Not indexed by this map**: none (no non-Python source files were found)

---

## 📦 Modules & Exported Symbols

### [`aegean_licensing/__init__.py`](aegean_licensing/__init__.py)
> *Aegean License texts and public certificate verification (issuing is private, ADR-017).*

**Size**: `15` lines (`428` bytes)

---

### [`aegean_licensing/__main__.py`](aegean_licensing/__main__.py)
> *Main execution entrypoint for python -m aegean_licensing.*

**Size**: `7` lines (`163` bytes)

---

### [`aegean_licensing/bounded_json.py`](aegean_licensing/bounded_json.py)
> *Bounded JSON loading for files that cross an untrusted boundary.*

**Size**: `158` lines (`5906` bytes)

**Classes:**
- `class ParseLimits`
- `class TooLarge` - *The input exceeded the byte cap before or during the bounded read.*
  - Method `.__init__(observed, limit, variable)`
- `class TooDeep` - *The input nested deeper than the parser is willing to recurse.*
  - Method `.__init__(depth, limit)`
- `class TooManyNodes` - *The input carries more structural nodes than the parser accepts.*
  - Method `.__init__(count, limit)`
- `class ConfigError` - *A configured parse limit is not a positive byte count with an optional MB/GB suffix.*

**Functions:**
- `def _reject_constant(value)` - *Refuse NaN/Infinity/-Infinity: strict JSON has no non-finite numbers.*
- `def _reject_duplicate_object(pairs)` - *Refuse duplicate object keys: last-wins would hide a tamper or merge artifact.*
- `def parse_limit(raw, *, default, variable)` - *Resolve one limit, accepting plain bytes or the binary suffixes MB and GB.*
- `def limits_from_env(environ)` - *Read the three limits from the environment, validating each value at startup.*
- `def _guard_structure(text, limits)` - *Reject depth and node bombs before json.loads can recurse or allocate freely.*
- `def load_bounded(path, limits)` - *Read and parse one JSON file under byte, depth and node limits.*

---

### [`aegean_licensing/bundler.py`](aegean_licensing/bundler.py)
> *Bundle the repository's licensing documents into the built Python package.*

**Size**: `52` lines (`1938` bytes)

**Functions:**
- `def bundle_documents(repo_root, destination_root)` - *Copy legal documents under destination_root, returning the number of files copied.*
- `def _has_files(directory)`
- `def _iter_sources(repo_root)`

---

### [`aegean_licensing/cert.py`](aegean_licensing/cert.py)
> *License Certificate Data Model and Cryptographic Hashing.*

**Size**: `190` lines (`7851` bytes)

**Classes:**
- `class LicenseCertificate` - *Immutable data transfer object representing a granted commercial license.*
  - Method `.__post_init__()`

**Functions:**
- `def _canonical_value(value)` - *Normalize a JSON value to the intersection of Python and JavaScript exact values.*
- `def compute_canonical_payload(data)` - *Serialize dictionary excluding digest and signature into deterministic UTF-8 bytes.*
- `def compute_digest(data)` - *SHA-256 of the format-2 digest domain and the canonical license payload.*
- `def compute_signature(data, secret_key)` - *HMAC-SHA256 of the format-2 signature domain and the canonical payload, keyed by the licensor.*
- `def cert_to_dict(cert)` - *Convert LicenseCertificate to dictionary representation.*
- `def _allowance_tuple(raw)` - *Allowances as a tuple; a lone string is one allowance, not a sequence of characters.*
- `def _format_number(raw)` - *The certificate format as an int; anything unreadable is format 0, which never verifies.*
- `def cert_from_dict(data)` - *Construct LicenseCertificate from raw dictionary data.*

---

### [`aegean_licensing/cli.py`](aegean_licensing/cli.py)
> *Aegean License Certificate verification command line (`aegean-license verify`).*

**Size**: `120` lines (`5174` bytes)

**Functions:**
- `def _build_parser()`
- `def _handle_verify(args)`
- `def main(argv)`

---

### [`aegean_licensing/fingerprint.py`](aegean_licensing/fingerprint.py)
> *A stable identity for the rules a verification result was produced under.*

**Size**: `62` lines (`2403` bytes)

**Classes:**
- `class VerificationProfile`
- `class FingerprintMismatch` - *Two results were produced under different verification rules.*

**Functions:**
- `def ruleset_fingerprint(profile, rule_digests)` - *SHA-256 over the declarative profile and the ordered rule identities.*
- `def compare_results(left, right)` - *Refuse to compare results whose ruleset fingerprints differ or are missing.*

---

### [`aegean_licensing/license_terms.py`](aegean_licensing/license_terms.py)
> *Canonical license registry: the types, scopes, tiers, and term digests a certificate may cite.*

**Size**: `178` lines (`7310` bytes)

**Classes:**
- `class LicenseTerms` - *One operative license agreement and the vocabulary its certificates may use.*
  - Property `.is_operative`

**Functions:**
- `def _registry_paths()`
- `def _load_registry_document()`
- `def load_registry()` - *Return every registered license keyed by its canonical name.*
- `def resolve_license(key, require_operative)` - *Look up a license key, refusing unknown or non-operative agreements.*
- `def normalize_document_text(text)` - *Normalize line endings before hashing so a checkout's EOL style cannot change the digest.*
- `def compute_terms_digest(document_text)` - *Return the SHA-256 of a license document's normalized UTF-8 text.*
- `def _document_paths(document)`
- `def read_license_document(terms)` - *Read the operative agreement text from the checkout or the packaged resources.*
- `def terms_digest(terms)` - *Return the digest of the agreement text a certificate must cite. An agreement whose text no*

---

### [`aegean_licensing/metadata.py`](aegean_licensing/metadata.py)
> *Validation and normalization for certificate fields that reach a renderer.*

**Size**: `34` lines (`1448` bytes)

**Classes:**
- `class MetadataError` - *A rendered certificate field carries markup or a control character.*
  - Method `.__init__(field, category, message)`

**Functions:**
- `def normalize_metadata_text(field, value, max_bytes)` - *Collapse whitespace, reject markup/control characters, and cap UTF-8 length.*

---

### [`aegean_licensing/register.py`](aegean_licensing/register.py)
> *Public certificate register: which certificates AegeanWorks issued, and which it revoked (ADR-013).*

**Size**: `201` lines (`9948` bytes)

**Classes:**
- `class RegisterEntry` - *One issued certificate, as the public may see it.*
- `class RegisterDocument` - *The register file, including the freshness window that bounds its revocation view.*
  - Method `.freshness(moment)` - *Whether the register is fresh at `moment`; a missing window is not fresh.*

**Functions:**
- `def _parse_timestamp(value, field)`
- `def _parse_date(value, field)`
- `def load_register_document(path)` - *Read the register and its freshness window; a missing file is an empty v2 document.*
- `def load_register(path)` - *Every entry keyed by certificate id; a missing register is empty.*
- `def entry_effective_date(entry)` - *The date a revocation takes effect: its recorded invalidity date, else the publication date.*

---

### [`aegean_licensing/verifier.py`](aegean_licensing/verifier.py)
> *Commercial License Certificate Verification Module.*

**Size**: `476` lines (`20884` bytes)

**Classes:**
- `class VerificationResult` - *Outcome of validating a License Grant Certificate.*

**Functions:**
- `def _date_moment(value)` - *End of the named UTC day, used when a caller asks for an as-of/historical check.*
- `def _type_error(data)` - *A field whose JSON type cannot be read safely, or None.*
- `def verify_certificate(target, secret_key, check_project, reference_date, register_path, as_of)` - *Verify authenticity, tamper-resistance, expiration, and scope of a license certificate. With*

---

### [`setup.py`](setup.py)
> *Build hook that bundles the repository's legal documents into the wheel.*

**Size**: `29` lines (`887` bytes)

**Classes:**
- `class BundleDocuments` - *Copy licenses, policies, and the CLA workflow into the built package.*
  - Method `.run()`

**Functions:**
- `def _load_bundler()`

---

### [`tests/__init__.py`](tests/__init__.py)
> *Test suite for aegean-licensing.*

**Size**: `1` lines (`39` bytes)

---

### [`tests/fixtures.py`](tests/fixtures.py)
> *Test-only certificate builder (ADR-017).*

**Size**: `95` lines (`3948` bytes)

**Functions:**
- `def day(offset)` - *The ISO date `offset` days from today; negative offsets are in the past.*
- `def moment(offset)` - *The UTC timestamp at midnight, `offset` days from today.*
- `def issue_certificate(licensee_name, licensee_contact, license_type, projects, scope, is_perpetual, expires_at, notes, secret_key, cert_id, issued_at, tier, allowances)`
- `def write_register(path, *certs, revoked, reason_code, invalidity_date, generated_at, next_update, revoked_at)` - *A version-2 register listing `certs`, with the ids in `revoked` marked revoked.*

---

### [`tests/test_bounded_json.py`](tests/test_bounded_json.py)
> *Unit tests for bounded JSON loading (IDEA-118).*

**Size**: `136` lines (`5786` bytes)

**Classes:**
- `class TestParseLimits`
  - Method `.test_plain_bytes_and_binary_suffixes()`
  - Method `.test_invalid_values_are_config_errors_not_silent_defaults()`
  - Method `.test_environment_limits_are_read_and_validated()`
- `class TestLoadBounded`
  - Method `.setUp()`
  - Method `.write(name, content)`
  - Method `.test_file_exactly_at_the_byte_cap_parses()`
  - Method `.test_one_byte_over_the_cap_is_too_large()`
  - Method `.test_depth_is_bounded_below_the_byte_cap()`
  - Method `.test_node_count_is_bounded()`
  - Method `.test_utf8_bom_is_accepted()`
  - Method `.test_environment_limits_are_honored_by_default()`
  - Method `.test_corrupt_json_under_the_cap_raises_a_value_error()`
  - Method `.test_non_standard_constants_are_rejected()`
  - Method `.test_duplicate_object_keys_are_rejected()`
  - Method `.test_directory_is_a_value_error_not_an_os_error()`
  - Method `.test_register_loader_uses_the_bounded_path()`
  - Method `.test_verifier_file_loader_uses_the_bounded_path()`

---

### [`tests/test_bundler.py`](tests/test_bundler.py)
> *Unit tests for bundling licensing documents into the built package.*

**Size**: `54` lines (`2421` bytes)

**Classes:**
- `class TestBundler` - *Test document discovery and copy layout.*
  - Method `.setUp()`
  - Method `.test_documents_are_copied_into_package_resources()`
  - Method `.test_empty_repository_is_rejected()`
  - Method `.test_partial_repository_is_rejected_with_the_missing_sources()`

---

### [`tests/test_cert.py`](tests/test_cert.py)
> *Unit tests for LicenseCertificate and cryptographic utilities.*

**Size**: `110` lines (`3977` bytes)

**Classes:**
- `class TestLicenseCertificate` - *Test certificate data transfer object and canonical hashing.*
  - Method `.test_cert_is_frozen()`
  - Method `.test_canonical_payload_is_deterministic()`
  - Method `.test_digest_computation()`
  - Method `.test_format_2_binds_digest_and_signature_to_their_own_domains()`
  - Method `.test_signature_computation()`
  - Method `.test_to_and_from_dict_roundtrip()`
  - Method `.test_allowances_order_is_canonical()`
  - Method `.test_direct_allowances_string_is_one_allowance()`
  - Method `.test_bool_canonicalizes_as_bool_not_int()`

---

### [`tests/test_cli.py`](tests/test_cli.py)
> *Unit tests for the public verification command line.*

**Size**: `134` lines (`6255` bytes)

**Classes:**
- `class TestCLI` - *The public CLI verifies; issuing and revoking are private (ADR-017).*
  - Method `.setUp()`
  - Method `.write_cert(cert)`
  - Method `.run_cli(*argv)`
  - Method `.test_version_output()`
  - Method `.test_only_verify_is_public()`
  - Method `.test_verify_against_the_register()`
  - Method `.test_as_of_reports_a_historical_key_compromise_as_valid()`
  - Method `.test_a_malformed_as_of_date_is_a_clean_error()`
  - Method `.test_unregistered_certificate_fails_with_the_register()`
  - Method `.test_verify_without_register_reports_not_checked()`
  - Method `.test_empty_register_path_is_a_usage_error()`
  - Method `.test_an_explicitly_missing_register_is_an_error()`
  - Method `.test_the_public_cli_has_no_signing_key_option()`

---

### [`tests/test_fingerprint.py`](tests/test_fingerprint.py)
> *Unit tests for the verification-ruleset fingerprint (IDEA-076).*

**Size**: `53` lines (`2252` bytes)

**Classes:**
- `class TestFingerprint`
  - Method `.test_default_fingerprint_is_stable_and_order_independent()`
  - Method `.test_a_profile_change_changes_the_fingerprint()`
  - Method `.test_compare_accepts_equal_fingerprints_and_rejects_mismatch()`
  - Method `.test_unfingerprinted_results_never_compare_equal()`
  - Method `.test_verifier_results_carry_the_default_fingerprint()`

---

### [`tests/test_license_terms.py`](tests/test_license_terms.py)
> *Unit tests for the frozen text of operative agreements (ADR-013).*

**Size**: `93` lines (`4655` bytes)

**Classes:**
- `class TestFrozenTerms` - *A certificate cites an agreement's digest, so an issued agreement's text must never change.*
  - Method `.test_every_operative_agreement_pins_its_text()`
  - Method `.test_an_edited_agreement_is_refused_and_fails_verification()`
  - Method `.test_an_unpinned_agreement_still_yields_its_digest()`
  - Method `.test_boolean_registry_version_is_rejected()`
  - Method `.test_document_outside_the_repository_is_rejected()`
  - Method `.test_sha256_must_be_hex_when_pinned()`
  - Method `.test_empty_vocabulary_strings_are_rejected()`

---

### [`tests/test_metadata.py`](tests/test_metadata.py)
> *Unit tests for rendered certificate metadata validation (IDEA-090).*

**Size**: `69` lines (`3608` bytes)

**Classes:**
- `class TestMetadata`
  - Method `.test_normal_text_survives_and_whitespace_is_collapsed()`
  - Method `.test_angle_brackets_are_rejected()`
  - Method `.test_control_and_line_separator_characters_are_rejected()`
  - Method `.test_utf8_length_is_capped()`
  - Method `.test_cert_from_dict_rejects_unsafe_metadata()`
  - Method `.test_cert_from_dict_normalizes_notes_and_crypto_fields()`
  - Method `.test_cert_from_dict_normalizes_project_and_allowance_spaces()`

---

### [`tests/test_register.py`](tests/test_register.py)
> *Unit tests for reading the public certificate register (ADR-013, ADR-017).*

**Size**: `353` lines (`18217` bytes)

**Classes:**
- `class TestRegister` - *The register is the public proof of issuance and revocation.*
  - Method `.setUp()`
  - Method `.issue(name)`
  - Method `.test_the_published_register_is_valid_and_holds_no_personal_data()`
  - Method `.test_registered_unregistered_and_revoked()`
  - Method `.test_a_listed_id_with_another_digest_is_unregistered()`
  - Method `.test_a_malformed_register_is_reported_not_raised()`
  - Method `.test_an_unknown_status_is_refused_not_treated_as_valid()`
  - Method `.test_a_non_text_digest_is_refused_instead_of_crashing_compare_digest()`
  - Method `.test_a_missing_register_is_empty()`
  - Method `.test_verifying_against_a_missing_register_is_an_error()`
  - Method `.test_register_rejects_malformed_issued_at()`
  - Method `.test_register_rejects_empty_license_type_and_cert_id()`
  - Method `.test_boolean_version_is_rejected_not_read_as_v1()`
  - Method `.test_non_object_register_is_a_value_error_not_an_attribute_error()`
- `class TestRegisterVersionTwo` - *Freshness, typed revocation and as-of behavior (IDEA-935, IDEA-948).*
  - Method `.setUp()`
  - Method `.issue(name)`
  - Method `.test_a_stale_register_is_refused()`
  - Method `.test_a_version_one_register_is_undated()`
  - Method `.test_a_future_generated_at_is_refused()`
  - Method `.test_version_two_requires_freshness_metadata()`
  - Method `.test_freshness_window_is_bounded()`
  - Method `.test_freshness_with_a_naive_moment_is_an_error_not_a_crash()`
  - Method `.test_version_one_rejects_version_two_entry_fields()`
  - Method `.test_an_unknown_reason_code_is_refused()`
  - Method `.test_invalidity_date_requires_a_retroactive_code()`
  - Method `.test_invalidity_date_cannot_be_after_revocation()`
  - Method `.test_key_compromise_is_valid_as_of_before_the_effective_date()`
  - Method `.test_a_non_retroactive_revocation_is_revoked_as_of_any_date()`
  - Method `.test_as_of_before_issuance_is_not_yet_issued()`
  - Method `.test_as_of_and_reference_date_are_exclusive()`
  - Method `.test_a_historical_question_is_judged_against_todays_register_not_the_asked_date()`
  - Method `.test_a_stale_register_still_refuses_a_historical_question()`
- `class TestAllowances` - *ACL-1.0 exceptions are checked certificate data (ADR-014).*
  - Method `.test_allowances_verify_and_tampering_is_caught()`
  - Method `.test_a_self_consistent_unknown_allowance_is_invalid()`
  - Method `.test_allowances_given_as_a_string_are_one_allowance()`

---

### [`tests/test_verification_spec.py`](tests/test_verification_spec.py)
**Size**: `73` lines (`3098` bytes)

**Classes:**
- `class VerificationSpecTests`
  - Method `.setUp()`
  - Method `.test_vector_digest_matches_the_python_canonicalization()`
  - Method `.test_vector_pins_non_ascii_and_projects_sorting()`
  - Method `.test_ascii_escaping_matches_the_javascript_quote_function()`
  - Method `.test_numbers_are_safe_integers_in_both_runtimes()`
  - Method `.test_vector_is_not_an_issued_certificate()`
  - Method `.test_vector_uses_the_format_two_contract()`
  - Method `.test_spec_names_the_digest_and_the_vector()`

---

### [`tests/test_verifier.py`](tests/test_verifier.py)
> *Unit tests for commercial license certificate verifier.*

**Size**: `443` lines (`19584` bytes)

**Classes:**
- `class TestVerifier` - *Test certificate verification, tamper detection, terms, and scope checking.*
  - Method `.setUp()`
  - Method `.test_verify_valid_certificate_without_key_is_tamper_evident_only()`
  - Method `.test_verify_signed_certificate_with_key_is_authentic()`
  - Method `.test_self_issued_forgery_passes_digest_but_is_not_authentic()`
  - Method `.test_verify_from_json_file()`
  - Method `.test_a_utf8_bom_file_is_read()`
  - Method `.test_a_json_file_that_is_not_an_object_is_invalid_not_a_crash()`
  - Method `.test_verify_detects_tampered_digest()`
  - Method `.test_verify_detects_tampered_payload_field()`
  - Method `.test_verify_hmac_signature()`
  - Method `.test_verify_expired_certificate()`
  - Method `.test_verify_scope_filtering()`
  - Method `.test_unknown_license_type_is_rejected()`
  - Method `.test_terms_digest_mismatch_is_rejected()`
  - Method `.test_unknown_tier_is_rejected()`
  - Method `._payload(**overrides)`
  - Method `.test_perpetual_certificate_with_expiry_is_rejected()`
  - Method `.test_term_limited_certificate_without_expiry_is_rejected()`
  - Method `.test_malformed_field_types_are_invalid_not_a_crash()`
  - Method `.test_null_allowances_is_invalid_not_coerced()`
  - Method `.test_project_scope_check_with_mixed_project_types_does_not_crash()`
  - Method `.test_missing_projects_defaults_to_every_project()`
  - Method `.test_a_non_hyphenated_expiry_is_invalid()`
  - Method `.test_an_unknown_scope_is_invalid()`
  - Method `.test_an_empty_scope_is_invalid()`
  - Method `.test_non_ascii_terms_digest_is_invalid_not_a_crash()`
  - Method `.test_non_ascii_signature_is_tampered_not_a_crash()`
- `class TestCertificateFormat` - *Only format-2 certificates, each with a random 256-bit serial, verify (ADR-018).*
  - Method `.test_a_fresh_certificate_is_format_2_with_a_serial()`
  - Method `.test_a_format_1_certificate_is_rejected_even_when_self_consistent()`
  - Method `.test_a_relabelled_format_1_certificate_is_tampered()`
  - Method `.test_a_bad_serial_is_invalid()`
  - Method `.test_malformed_as_of_and_reference_date_are_invalid_not_a_crash()`
  - Method `.test_float_format_is_unsupported()`
  - Method `.test_deeply_nested_or_circular_target_is_invalid_not_a_crash()`
  - Method `.test_non_string_check_project_is_invalid_not_a_crash()`
  - Method `.test_empty_check_project_is_invalid_not_valid()`
  - Method `.test_a_non_operative_license_is_refused()`
  - Method `.test_a_historical_signature_without_register_is_valid_as_of()`

---

### [`tests/test_workflow_assets.py`](tests/test_workflow_assets.py)
> *Asset tests for the CLA workflow, CI workflow, and packaging manifest.*

**Size**: `121` lines (`6517` bytes)

**Classes:**
- `class TestWorkflowAssets` - *Test the durable CLA register, workflow wiring, and manifest coverage.*
  - Method `.test_cla_register_is_valid_json()`
  - Method `.test_workflow_records_evidence_and_honours_revocation()`
  - Method `.test_cla_result_is_a_commit_status_the_comment_run_can_turn_green()`
  - Method `.test_ci_workflow_runs_tests_and_checks_the_wheel()`
  - Method `.test_cla_register_preserves_schema_version()`
  - Method `.test_cla_signatures_sort_is_deterministic()`
  - Method `.test_cla_write_path_rechecks_revocation()`
  - Method `.test_manifest_covers_legal_documents()`
  - Method `.test_docs_name_the_operative_personal_license()`

---
