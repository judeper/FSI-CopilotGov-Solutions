# Evidence Export Guide

## Evidence Types

### copilot-model-inventory

Records each in-scope generative AI model entry as carried in the firm's model inventory, including Microsoft 365 Copilot, Copilot agents, Microsoft Foundry projects, Azure OpenAI or Foundry model deployments, and approved Foundry partner or community provider models.

**Schema fields**

- `modelId` — internal inventory identifier
- `modelSource` — source category such as `microsoft365copilot`, `foundry`, `azureopenai`, or `partner`
- `modelName` — product, deployment, or catalog model name
- `modelFamily` — model family or service family
- `modelVersion` — version, model ID, or release wave reference
- `modelProvider` — Microsoft, Microsoft / OpenAI, or approved provider name
- `deploymentType` — Microsoft 365 service, Foundry direct model, Azure OpenAI deployment, partner/community model, or agent deployment type
- `regionOrCloud` — tenant region, Azure region, or provider cloud scope
- `lifecycleStatus` — generally available, preview, approved-for-evaluation, approved-for-production, deprecated, or retired
- `contentSafetyProfile` — applicable content safety or guardrail profile reference
- `responsibleAiReference` — Responsible AI, transparency, or provider attestation reference
- `intendedUse` — approved use cases
- `materialityTier` — firm-assigned model materiality (high, medium, low)
- `owner` — accountable business owner
- `validationStatus` — attestation, validated, validated-with-limitations, pending
- `attestationLastReviewedAt` — last provider or model attestation review timestamp
- `attestationNextReviewDue` — next attestation review due timestamp
- `lastReviewedAt` — last inventory review timestamp

### validation-summary

Records the validation scope and findings adapted for vendor-supplied or platform-hosted generative AI models.

**Schema fields**

- `modelId`
- `validationApproach` — validation scope description; may cite SR 11-7 / OCC 2011-12 principles where the firm has adopted them as internal policy
- `conceptualSoundnessNotes`
- `outputTestingScope`
- `limitationsLog`
- `findings` — list of validation findings
- `independentChallengeStatus`
- `nextValidationDue`

### ongoing-monitoring-log

Records ongoing monitoring observations.

**Schema fields**

- `observationId`
- `observedAt`
- `samplingCadence`
- `outputSampleSize`
- `highRiskOutputCount`
- `userFeedbackSignal`
- `driftIndicator`
- `escalation` — referenced incident or escalation identifier when present
- `notes`

### content-safety-and-guardrails

Records content safety and guardrail evidence for in-scope Foundry, Azure OpenAI, and other model deployments where applicable.

**Schema fields**

- `guardrailProfileId` — internal profile or policy identifier
- `contentSafetyResourceStatus` — Azure AI Content Safety resource status or applicability note
- `promptShields` — Prompt Shields policy/configuration status
- `groundednessDetection` — groundedness detection status where supported
- `protectedMaterialDetection` — protected-material detection status where supported
- `filterThresholds` — configured moderation thresholds by category
- `reviewCadenceDays` — expected guardrail review cadence
- `exceptions` — approved exceptions or references to exception records
- `lastValidatedAt` — most recent guardrail validation timestamp

### third-party-due-diligence

Records vendor governance evidence reviewed for Microsoft and applicable Foundry partner or community providers.

**Schema fields**

- `vendor` — Microsoft or approved provider name
- `reviewCycle` — annual, semi-annual, quarterly
- `lastReviewedAt`
- `nextReviewDue`
- `evidenceReferences` — list of reviewed artifacts (SOC report, Responsible AI documentation, Copilot transparency notes, provider transparency notes, model cards, or attestations)
- `openItems`
- `reviewer`

## Package Contract

Each artifact is written as a JSON file with a SHA-256 companion file (`.sha256`). The file contents include:

- `solution`
- `tier`
- `generatedAt`
- `runtimeMode` — always `local-stub` in v0.1.3
- `warning` — note that the artifact contains representative sample data
- `records` — list of artifact-specific records

## Control Mappings

| Control | Primary Evidence | How GMG Supports Compliance |
|---------|------------------|-----------------------------|
| 3.8a | `copilot-model-inventory`, `validation-summary`, `content-safety-and-guardrails` | Documents model registration, validation scope, and guardrail posture for generative AI. SR 26-2 / OCC Bulletin 2026-13 places generative AI outside its scope; firms that apply SR 11-7 / OCC 2011-12 principles do so as internal policy |
| 3.8 | `copilot-model-inventory`, `validation-summary`, `content-safety-and-guardrails` | Helps meet AI model governance and risk assessment expectations for vendor-supplied and platform-hosted models |
| 3.1 | `copilot-model-inventory`, `content-safety-and-guardrails` | Indirect only: records intended use and guardrail settings for acceptable use review. Control 3.1 covers Copilot audit logging, which GMG doesn't collect |
| 3.11 | `third-party-due-diligence` | Indirect only: records AI provider reviews for Microsoft and other providers the firm uses. Vendor risk management is Control 1.10; check Control 3.11's scope before relying on this row |
| 3.12 | `ongoing-monitoring-log`, `content-safety-and-guardrails` | Records monitoring observations, guardrail exceptions, and escalation references as hashed sample evidence. Incident reporting is Control 4.9 |

## Microsoft Learn References

- [Foundry Models sold directly by Azure](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) — Microsoft Learn, last updated 2026-04-17; states that models sold directly by Azure include Azure OpenAI models and selected models from top providers.
- [What is Azure AI Content Safety?](https://learn.microsoft.com/azure/ai-services/content-safety/overview) — Microsoft Learn; documents Content Safety APIs for moderation, Prompt Shields, protected-material detection, and groundedness detection (preview; retires April 30, 2027 in Azure AI Content Safety and Azure OpenAI).

## Examiner Notes

The evidence package is recommended to be reviewed alongside the firm's broader model risk management policy, the Copilot acceptable use policy, the content safety and guardrail standard, and the third-party risk management framework. GMG does not on its own meet a firm's model risk or AI governance program, or any framework the firm adopts, such as NIST AI RMF 1.0 or ISO/IEC 42001. SR 26-2 / OCC Bulletin 2026-13 replaced SR 11-7 / OCC Bulletin 2011-12, places generative AI outside its scope and sets no enforceable requirements; firms should validate that the artifacts complete the evidence set required by their internal program.
