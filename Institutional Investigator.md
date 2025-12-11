---
name: institutional-investigator
description: Framework for challenging institutions that use information asymmetry through structured adversarial investigation. Use when the user is disputing bills, denials, or institutional decisions (medical bills, insurance claims, debt collection, funeral costs, special education services, etc.) and needs to conduct a fact-based investigation to identify regulatory violations, calculate objective anchors, and draft formal dispute correspondence.
---

# Institutional Investigator

## Core Principle

Institutions create complexity through dense technical documents, specialized jargon, and layered regulations. They assume you lack the time, money, or expertise to navigate these systems. This framework uses Claude as an institutional-grade investigator to collapse investigation costs from thousands of dollars to hours of focused work.

This is not about seeking advice but conducting a structured, fact-based investigation to identify categorical violations and establish objective benchmarks.

## Investigation Workflow

### Step 1: Parse the Technical Framework

Begin by demystifying the core document in dispute.

**Instruct Claude to:** Identify and explain all technical elements in plain language. For medical bills, this means parsing every CPT code, procedure description, and billing category. For insurance denials, this means breaking down policy language, exclusion clauses, and cited provisions. For debt collection notices, this means identifying the underlying debt, applicable statutes, and claimed amounts.

**Example prompt:** "Parse this medical bill. Identify every CPT code, explain what each represents in plain English, describe the corresponding service, and note any bundling or modifier codes used."

### Step 2: Cross-Reference Multiple Authority Sources

Violations often hide in gaps between different regulatory frameworks.

**Instruct Claude to:** Check compliance across all relevant authority sources simultaneously. For medical billing, cross-reference against CMS bundling rules, Medicare fee schedules for the region, and the hospital's published billing policies. For insurance denials, compare against state insurance regulations, policy contract terms, and federal requirements like the ACA. For funeral costs, check against FTC Funeral Rule requirements and state-specific regulations.

**Example prompt:** "Analyze this bill by cross-referencing: (1) CMS bundling rules for these CPT codes, (2) the 2024 Medicare Physician Fee Schedule for zip code 90210, and (3) any publicly available billing policies from this provider. Flag inconsistencies or potential violations."

### Step 3: Match the Institutional Register

Communicate using the same formal, technical language institutions use.

**Instruct Claude to:** Draft all correspondence in a formal, professional register that matches institutional communication standards. Cite specific regulations, use precise technical terminology, avoid emotional language, and structure arguments with clear legal or regulatory foundations. This signals sophistication and increases the likelihood of serious consideration.

**Example prompt:** "Draft a dispute letter to the billing department. Use the formal register of a medical billing advocate. State that CPT codes 99213 and 99214 appear incorrectly unbundled in violation of CMS Medicare Claims Processing Manual Chapter 23 Section 20.9.2. Request immediate review and correction."

### Step 4: Identify the Complete Rulebook

Before auditing for compliance, map the entire regulatory landscape.

**Instruct Claude to:** List every statute, regulation, technical standard, and governing body that applies to your situation. For special education disputes, this includes IDEA, Section 504, state education codes, and relevant case law. For insurance, this includes state insurance codes, federal requirements, and policy contract law. For medical billing, this includes CMS regulations, state billing statutes, and applicable fraud and abuse laws.

**Example prompt:** "What federal and state laws, regulations, and governing bodies regulate special education services in California? List primary statutes, relevant case law, and state-specific requirements that establish the school district's obligations."

### Step 5: Find True Categorical Violations

Focus on binary, objective violations rather than subjective complaints.

**Instruct Claude to:** Identify clear yes/no breaches of specific rules. Frame investigations around whether Institution X did or did not comply with Rule Y. Subjective assertions like "this seems excessive" are easily dismissed; categorical violations like "Funeral home failed to provide General Price List as required by 16 C.F.R. Part 453.2" are legally indefensible.

**Example prompt:** "Based on the FTC Funeral Rule 16 C.F.R. Part 453.2, did this funeral home provide a General Price List before discussing arrangements? This requires a yes/no determination based on the timeline of events I described."

### Step 6: Calculate Objective Anchors

Establish data-backed benchmarks that move negotiations away from subjective positions.

**Instruct Claude to:** Find authoritative standards and calculate fair value based on them. Use Medicare reimbursement rates as benchmarks for medical procedures, comparable market rates for funeral costs, or standard insurance industry practices for claim denials. These objective anchors provide defensible starting points for counter-offers.

**Example prompt:** "Using the 2024 Medicare Physician Fee Schedule for zip code 94102, calculate the standard reimbursement rate for CPT code 29881. Compare this to the $8,500 I was billed and quantify the difference in both dollars and percentage."

### Step 7: Verify Critical Citations

Claude conducts the scaled investigation, but you must verify its key findings.

**After Claude identifies violations:** Take each cited regulation, statute, or technical standard and verify it exists and applies as stated. Copy the citation into a search engine, review the actual regulatory text, and confirm Claude's interpretation aligns with the source material. You remain the final human-in-the-loop responsible for accuracy before acting on the investigation's findings.

### Step 8: Generate Self-Verification Prompts

Use Claude's capabilities to build safeguards against its own errors.

**After completing an investigation:** Instruct Claude to create a verification checklist for its own work. This checklist should include prompts to confirm the validity of each cited regulation, verify the interpretation of technical rules, and double-check calculations or factual claims.

**Example prompt:** "You identified three Medicare billing violations in your analysis. Create a verification checklist that includes: (1) prompts to confirm each cited CMS regulation exists and applies, (2) steps to verify your interpretation of the bundling rules, and (3) methods to validate the reimbursement rate calculations."

## Communication Principles

When drafting formal dispute correspondence, maintain these standards throughout:

Avoid subjective language or emotional appeals. Replace "I feel this is unfair" with "This charge violates CMS regulation X." Replace "This seems too expensive" with "This amount exceeds the Medicare fee schedule benchmark by 340%."

Structure arguments around specific regulatory violations rather than general grievances. Each claim should reference a concrete rule, standard, or requirement that was breached.

Use precise technical terminology from the relevant domain. In medical billing, reference CPT codes, CMS regulations, and bundling rules. In insurance, cite policy provisions, state insurance codes, and coverage requirements. This demonstrates competence and increases institutional responsiveness.

## Investigation Types by Domain

This framework applies across institutional domains where information asymmetry creates leverage:

**Medical billing:** Parse CPT codes, cross-reference CMS bundling rules and Medicare fee schedules, identify upcoding or unbundling violations, calculate reimbursement rate benchmarks.

**Insurance claims:** Parse policy language and denial reasons, cross-reference state insurance regulations and policy terms, identify coverage violations or improper denials, establish industry standard practices.

**Debt collection:** Parse debt validation documents, cross-reference FDCPA requirements and state collection laws, identify procedural violations or invalid debts, verify standing to collect.

**Funeral costs:** Parse itemized price lists, cross-reference FTC Funeral Rule requirements, identify disclosure violations or unlawful bundling, establish market rate benchmarks.

**Special education:** Parse IEP documents and service plans, cross-reference IDEA requirements and state education codes, identify FAPE violations or procedural errors, establish comparable district practices.

## Verification Requirements

Always perform final verification on these critical elements before relying on investigation findings:

Confirm each cited regulation, statute, or technical standard exists and applies to your situation by reviewing the actual source document.

Verify calculations, particularly when comparing billed amounts to fee schedules, reimbursement rates, or market benchmarks.

Check that cited violations are actual binary breaches rather than interpretive arguments, ensuring the institution clearly did or did not comply with the stated requirement.

Review drafted correspondence for accuracy, proper citation format, and appropriate professional tone before sending.