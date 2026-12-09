# Deployed Model and Domain Data

## Selected backend

It differs from the previously inspected GitHub version in its UGC_HOST
scoring branch. Publish the selected backend version alongside any results
measured using it.

## Required runtime files

The current backend loads these filenames relative to its working directory:

```text
FINAL_HARD_RETRAINED_PHISHING_MODEL.pkl
top_1m_domains.pkl
```

Place them in the repository root and start the backend from that directory.

This models/ directory contains documentation. Moving artifacts into it
requires updating the backend's loading paths.

## Final model checksum

The locally inspected final model has:

- Size: 7,018,490 bytes.
- SHA-256:

```text
aadccbcd0819905997edbacf744ef04d366bbfc72a8716246abf80c96cd81228
```

The checksum identifies the inspected bytes. It does not establish
accuracy, training provenance or artifact safety.

Only deserialize model files from a trusted source.

## Model-loading format

The backend supports:

- A dictionary bundle containing a `model` key.
- A directly serialized classifier.

When a bundle contains `feature_names`, the backend uses that saved order.
The actual artifact contents have not been independently inspected by
loading the model during this review.

## Default feature order

When no saved feature order is available, the backend defines:

```text
url_length
domain_len
url_entropy
sub_domain
digit_count
special_chars_count
slash_count
https_flag
domain_entropy
keyword_flag
ip_flag
hyphen_count
query_length
at_flag
subdomain_spoof_flag
path_brand_spoof_flag
has_suspicious_ext
is_in_top_1m
has_redirect_param
is_ugc_domain
```

Training and inference must use matching feature definitions and order.
The domain-list artifact also affects feature extraction and scoring.

## Selected decision policy

For fresh computed scores:

| Status | Danger score |
|---|---|
| SAFE | <=20 |
| WARNING | >20 and <80 |
| DANGEROUS | >=80 |

The local UGC_HOST branch clamps its computed danger score to 70–79,
producing WARNING through this path.

Cached blocklist decisions can follow a different path.

## Training provenance

The included historical notebooks export:

- `retrained_phishing_xgboost_model.pkl`
- `test.pkl`

The inspected notebooks did not establish the export procedure for:

```text
FINAL_HARD_RETRAINED_PHISHING_MODEL.pkl
```

Do not identify either historical notebook as the source of the final
artifact until this relationship is verified.

Do not rename a different model and assume it is equivalent.

## Artifact availability

The final model and domain-list artifact currently exist in the local
project folder.

A public download location has not been established in this documentation.
A fresh clone alone therefore does not provide a complete runnable model.

To support reproduction, provide an authorized artifact download or a
verified training/export procedure, together with:

- Dependency versions.
- Training data identifiers.
- Feature definitions.
- Evaluation split.
- Artifact checksums.
- Model and scoring-policy version.
