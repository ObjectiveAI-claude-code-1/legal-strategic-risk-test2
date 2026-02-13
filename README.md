# legal-strategic-risk-test2

Evaluates legal and strategic risks of library adoption across three dimensions: license compatibility, vendor lock-in potential, and ecosystem concentration risk.

## Overview

This vector.function accepts multiple software libraries in a project context and returns normalized risk scores expressing the relative safety of each library. The function uses an ensemble approach with three specialized evaluators:

1. **License Compatibility Risk** - Assesses GPL/AGPL conflicts, license clarity, and compatibility with project type (proprietary/open-source/SaaS/embedded)
2. **Vendor Lock-In Risk** - Evaluates API idiosyncrasy, proprietary data formats, platform coupling, and architectural opinions imposed by the library
3. **Ecosystem Concentration Risk** - Assesses the availability of alternatives, maintainer capacity, forkability, and single-point-of-failure dependencies

## Input Schema

```json
{
  "items": ["string"],  // Array of library descriptions (minimum 2)
  "project_context": {
    "project_type": "proprietary | open_source | saas | embedded",
    "platform_commitment": "aws_locked_in | multi_cloud | on_premise | flexible",
    "project_maturity": "prototype | beta | production | mature",
    "criticality": "optional | important | critical | mission_critical"
  }
}
```

## Output

Returns an array of normalized risk scores (0-1) where:
- **Higher values** = Lower risk (safer library to adopt)
- **Lower values** = Higher risk (more caution needed)
- **Sum to 1** = Probability distribution representing relative safety rankings
- **Length** = Number of input libraries

## Evaluation Framework

### License Compatibility
Evaluates whether the library's license is compatible with the project type and identifies potential GPL/AGPL conflicts. Considers transitive dependencies and license clarity.

Disqualifying patterns:
- GPL library for proprietary project
- AGPL library with SaaS usage requirements
- Unclear or missing license declarations

Safe patterns:
- MIT, Apache 2.0, BSD licenses
- Clear license with documented transitive dependencies
- Multiple licensing options

### Vendor Lock-In Risk
Evaluates the cost and difficulty of migrating away from the library if needed.

High lock-in patterns:
- Proprietary APIs with no standard equivalents
- Proprietary undocumented data formats
- Platform-specific coupling (AWS-only, GCP-specific)
- Architectural invasiveness requiring widespread refactoring

Low lock-in patterns:
- Standard-compliant APIs (JDBC-like, OpenTelemetry-like)
- Standard data formats (JSON, SQL, Parquet)
- Robust export and migration tools
- Clean abstraction boundaries

### Ecosystem Concentration Risk
Evaluates the risk of library abandonment or single points of failure.

High risk patterns:
- Single maintainer, no alternatives
- Inactive repository
- No forkability (proprietary build systems, obfuscated code)
- Critical to system operation

Low risk patterns:
- Multiple active maintainers
- Several viable alternatives
- Community support
- Modular, optional integration

## Context Modifiers

Risk assessments are modified by project context:

- **Platform Commitment**: If project is already committed to same platform, reduces platform coupling penalty
- **Project Maturity**: Early prototypes tolerate higher lock-in; mature systems face exponential migration costs
- **Criticality**: Mission-critical systems cannot tolerate inability to migrate; hobby projects tolerate more lock-in
- **Project Type**: Microservices naturally compartmentalize libraries; monoliths allow metastasis of impact

## Example Usage

```json
{
  "items": [
    "MIT-licensed JSON parser library with SPDX identifier, no transitive dependencies, implements standard JSON spec. Used by thousands of projects. Multiple active maintainers. Code is 500 lines, well-documented, easy to fork. Similar libraries available (Jackson, GSON, etc.).",
    "Apache 2.0 license, well-maintained by one developer. No corporate backing. 10,000 daily active users. No competitors. Functionality is non-critical. Code is 2,000 lines, well-documented, forkable."
  ],
  "project_context": {
    "project_type": "proprietary",
    "platform_commitment": "multi_cloud",
    "project_maturity": "production",
    "criticality": "important"
  }
}
```

Returns: `[0.65, 0.35]` indicating the first library is safer (broader ecosystem, more alternatives) while the second has moderate risk (single maintainer, no competitors).

## Architecture

The function uses a vector.function architecture with three mapped scalar.function tasks:

1. Each task calls a specialized evaluation function that returns a risk score
2. Tasks are mapped to execute once per library, producing parallel evaluation
3. Output expressions normalize results to sum to 1
4. Ensemble voting across tasks produces the final probability distribution
5. Higher scores (safer libraries) receive higher probability in the distribution

## Implementation Details

- **Input Transformation**: Parent function schema is adapted to each sub-function's expected schema through Starlark expressions
- **Mapped Execution**: Tasks execute in parallel, once per input library
- **Output Normalization**: Each task's vector output is normalized to sum to 1
- **Ensemble Averaging**: Three task outputs are averaged to produce final result
- **Minimum 2 Libraries**: Input schema enforces minItems: 2 to satisfy vector.function constraints

## Network Deployment

The function is deployable to distributed networks using:
- **Default Strategy**: Ensemble voting across three independent evaluators
- **Swiss System**: Supports parallel execution pools with input merging

All example inputs validate successfully and network tests pass with both strategies.