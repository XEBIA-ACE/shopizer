# Implementation Plan: 79a71314-1f3b-5b6f-b37b-d9335feb76e2

## Technical Context
- unresolved reference (component:ReadableProductMapper)
- unresolved reference (component:sm-shop/src/main/java/com/salesmanager/shop/mapper/order/ReadableOrderProductMapper.java)
- Codebase grounding snapshot (ee3892481247ba19)
- Accepted impact analysis (sha256:3e64bfc89bac0e55469d3c53a2064c2b67c0c9b81f9c881787c8349a8cd9d642)
- Implement only against Accepted impact analysis (revision 1) (fingerprint sha256:3e64bfc89bac0e55469d3c53a2064c2b67c0c9b81f9c881787c8349a8cd9d642)
- Resolve or explicitly accept the following implementation-readiness items:
  - Which facade classes (ProductFacadeImpl, ProductFacadeV2Impl, SearchFacadeImpl) call into ReadableProduct construction paths? Provider returned no callers/transactions.
  - What is the intended orchestrator class name/symbol and where will it live in sm-shop module?
  - Are there any ReadableProductPopulator/mapper symbols involved besides ReadableProductMapper variable in ReadableOrderProductMapper.java?
  - get_callers returned empty for ReadableProductMapper; cannot measure impacted facades.
  - get_callees returned empty; cannot identify downstream dependencies.
  - trace_transaction returned empty; no request/endpoint blast-radius can be quantified.
  - introspect_database returned empty; no DB exposure can be assessed.
  - No-match classification (all acceptance criteria unmapped): Initial classification (net-new capability) has a noted caveat: Only a single search pivot was attempted, and the requirement describes a fairly generic consolidation of mapping/populator wiring that could already exist under different names in many codebases. Without trying obvious synonyms, it's hard to be confident this is truly net-new rather than a refactor to an existing assembler/factory/component.
  - No-match consistency check raised a caveat about this classification: Only a single search pivot was attempted, and the requirement describes a fairly generic consolidation of mapping/populator wiring that could already exist under different names in many codebases. Without trying obvious synonyms, it's hard to be confident this is truly net-new rather than a refactor to an existing assembler/factory/component.
  - Requirement detail is incomplete (see evidence_gaps); no conflicting existing implementation was found

## Contract Changes
- No material API, event, or data contract change is evidenced.

## Security and Quality
- Preserve the security controls evidenced by ee3892481247ba19
- Preserve the availability, reliability, and observability constraints grounded by ee3892481247ba19

## Verification Plan
- **S1-AC1**: Given the codebase contains existing product facades that currently construct ReadableProduct DTOs, when ProductFacadeImpl constructs a ReadableProduct for any of its existing product retrieval/listing paths, then it delegates the ReadableProduct construction to the new centralized product mapping orchestrator rather than directly performing duplicated mapper/populator wiring within the facade.
- **S1-AC2**: Given the codebase contains an existing v2 product facade, when ProductFacadeV2Impl constructs a ReadableProduct for any of its existing product retrieval/listing paths, then it delegates the ReadableProduct construction to the centralized product mapping orchestrator rather than duplicating mapper/populator wiring within the v2 facade.
- **S1-AC3**: Given the codebase contains an existing search facade that returns product results, when SearchFacadeImpl constructs ReadableProduct instances for search results, then it delegates ReadableProduct construction to the centralized product mapping orchestrator rather than directly wiring/using ReadableProductPopulator in the facade.
- **S1-AC4**: Given the centralized product mapping orchestrator is introduced, when building the project with the existing Maven build, then compilation succeeds without changing the ReadableProduct DTO type used by the facades (ReadableProduct remains the facade-level output type where it is today).
- **S1-AC5**: Given the refactor is limited to delegation, when comparing public method signatures of the touched facades before vs after the change, then their public signatures remain unchanged (no API surface change at the facade interface/implementation boundary).
