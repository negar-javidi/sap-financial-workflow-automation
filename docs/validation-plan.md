# Proposed validation plan

**This is a plan, not an implemented test suite or a test-results report.**

| Area | Case | Expected behavior to verify |
| --- | --- | --- |
| Authorization | Unknown user or unauthorized company | Stop before any SAP-changing action. |
| Case validation | Invalid format or company/case mismatch | Reject the input and explain the mismatch. |
| Receipt parsing | Valid synthetic receipt | Extract and validate the expected amount, date and identifier. |
| Receipt parsing | Missing or ambiguous fields | Request review or stop; do not invent values. |
| Source freshness | Input source changes after preview | Require a fresh preview before continuing. |
| Operation mapping | Opening versus endorsement | Use the intended document type and valid amendment number. |
| Insurance | Opening, endorsement, refund and reduction fixtures | Apply the correct field mapping for each operation. |
| Duplicate attempts | Repeated add within one session | Exercise the implemented guard and verify its boundaries. |
| Ambiguous outcome | Timeout after add | Do not blindly retry; surface an uncertain state. |
| Fee attachment | Row succeeds, attachment does not | Report partial completion and avoid repeating the fee addition. |
| Human control | Operator rejects review or stops | No additional mutating action after the relevant checkpoint. |
| Final saving | End of either workflow | Verify that final Save is left to the operator. |
| Packaging | Clean Windows environment | Validate documented prerequisites and the packaged browser pair. |

Unit tests should use synthetic local fixtures. Browser tests should target a local mock page. Live SAP integration tests require a separately authorized test environment and must not run with production credentials in public CI.

For time-savings claims, record the same start/end boundaries in comparable manual and assisted cases, sample size, median/mean, failures and exceptions. Avoid describing an unmeasured objective as an achieved result.
