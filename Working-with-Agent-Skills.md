# Working with Agent Skills
* GitHub Copiloit Chat = `.github/skills/test-design/SKILL.md`
* Claude Code = `.claude/skills/test-design/SKILL.md`

```
---
name: test-design
description: Describe what this skill does and when to use it. Include keywords that help agents identify relevant tasks.
---

## Flow of test design skill
1. Analyze and Clarify Requirements
2. Design Test Cases via Core Test Techniques
3. Create Deliverable Artifacts

### 1. Analyze and Clarify Requirements
*   **Deconstruct Ambiguity:** Break down user stories into distinct inputs, conditions, business logic loops, and expected outputs.
*   **Identify Implicit Gaps:** Flag missing parameters (e.g., "What happens if the age field is left blank?" or "Does a floating-point number round up?").
*   **Define Scope Boundaries:** Establish clear entry and exit criteria for what qualifies as valid versus invalid system interactions.

### 2. Design Test Cases via Core Test Techniques
*   **Equivalence Partitioning (EP):** Group data domains to avoid testing identical behaviors.
*   **Boundary Value Analysis (BVA):** Isolate vulnerabilities at structural thresholds and off-by-one pivot points.
*   **Decision Tables:** Map multi-variable paths to ensure structural coverage over complex conditional flows.
*   **Negative Testing Matrix:** Intentionally inject corrupted, null, and non-primitive types to evaluate system resilience.

### 3. Create Deliverable Artifacts
*   **Standardized Serialization:** Document all structural test scenarios using clean, human-readable Markdown code.
*   **Tabular Structures:** Prioritize markdown table schemas with unique Test Case IDs to maximize visual scannability for development and QA stakeholders.

---

## Core Test Techniques Overview

| Technique | Primary Purpose | Optimization Mechanism |
| :--- | :--- | :--- |
| **Equivalence Partitioning (EP)** | Groups similar inputs into valid and invalid blocks. | Eliminates redundant test execution. |
| **Boundary Value Analysis (BVA)** | Targets system behaviors at extreme edge limits. | Catches off-by-one errors. |
| **Decision Table Testing** | Maps complex, multi-conditional business rules. | Ensures coverage of combined inputs. |

---

## Target Scenario Specification

To demonstrate the workflow and techniques, we analyze a **Premium Subscription Checkout System**:
*   **Age Limit:** Users must be between **18 and 65** years old to purchase.
*   **Promo Rules:** Active promo codes apply a 20% discount. Invalid codes trigger a warning flag.
*   **Authentication:** Non-members attempting checkout are redirected to account creation.

---

## Technique Implementation Matrix

### 1. Equivalence Partitioning (EP)

| Test Case ID | Partition Description | Input Type | Test Value | Expected System Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **TC_EP_001** | Underage User Partition (Invalid) | Age | `12` | Reject input; block purchase |
| **TC_EP_002** | Standard Working Age Partition (Valid) | Age | `30` | Accept input; allow system to proceed |
| **TC_EP_003** | Over-age User Partition (Invalid) | Age | `72` | Reject input; block purchase |

### 2. Boundary Value Analysis (BVA)

| Test Case ID | Boundary Target | Input Value | Expected System Behavior |
| :--- | :--- | :--- | :--- |
| **TC_BVA_001** | Lower Boundary External Neighbor (Invalid) | `17` | Reject input; display age restriction error |
| **TC_BVA_002** | Lower Boundary Edge (Valid Minimum) | `18` | Accept input; pass validation |
| **TC_BVA_003** | Lower Boundary Internal Neighbor (Valid) | `19` | Accept input; pass validation |
| **TC_BVA_004** | Upper Boundary Internal Neighbor (Valid) | `64` | Accept input; pass validation |
| **TC_BVA_005** | Upper Boundary Edge (Valid Maximum) | `65` | Accept input; pass validation |
| **TC_BVA_006** | Upper Boundary External Neighbor (Invalid) | `66` | Reject input; display age restriction error |

### 3. Data Validation & Negative Testing (Type & Structural Violations)

| Test Case ID | Field | Test Case Type | Input Value | Expected System Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **TC_NEG_001** | Age | Missing Value | `null` / `undefined` | Reject input; display "Age is required" |
| **TC_NEG_002** | Age | Empty String | `""` | Reject input; display "Age must be a number" |
| **TC_NEG_003** | Age | Non-numeric String | `"twenty-five"` / `"25a"` | Sanitize/Reject; block form submission |
| **TC_NEG_004** | Age | Special Characters | `"!@#"` | Block input or return validation error |
| **TC_NEG_005** | Age | Floating Point | `25.5` | Truncate integer or reject based on business rule |
| **TC_NEG_006** | Age | Extreme Overflows | `2147483648` (Int32 Max+1)| Graceful rejection; prevent buffer overflow |
| **TC_NEG_007** | Promo Code | Empty Payload | `null` | Process transaction normally without discount |
| **TC_NEG_008** | Promo Code | SQL Injection | `' OR '1'='1` | Sanitize input; flag as invalid code; log security event |

### 4. Use Case Decision Table

| Conditions & Actions | TC_DT_001 (Rule 1) | TC_DT_002 (Rule 2) | TC_DT_003 (Rule 3) | TC_DT_004 (Rule 4) |
| :--- | :---: | :---: | :---: | :---: |
| **Condition: User Logged In?** | Yes | Yes | No | No |
| **Condition: Has Valid Promo Code?** | Yes | No | Yes | No |
| **Action: Allow Premium Purchase** | **X** | **X** | | |
| **Action: Apply 20% Discount** | **X** | | | |
| **Action: Redirect to Account Registration**| | | **X** | **X** |

```