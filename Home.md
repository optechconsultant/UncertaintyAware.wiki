# ConformalGuard

ConformalGuard is middleware that sits between an application and its language model. It scores answers for risk and decides if they pass, need review, or should be flagged. It doesn't prove an answer is true. It just catches answers that look unusual compared to trusted data.

<table width="100%">
<tr>
<td width="50%" valign="top">

### Start Here
If you are new, read these in order:
1. [System Architecture](system-architecture)
2. [Scoring Design](scoring-design)
3. [Scorer Architecture](nonconformity-architecture)
4. [Calibration](calibration-design)
5. [Evaluation Plan](evaluation-plan)

</td>
<td width="50%" valign="top">

### Architecture & Design
Details on the pipeline and modules.
<br><br>
- [System Architecture](system-architecture)
- [Nonconformity Scorer](nonconformity-architecture)
- [Scoring Design](scoring-design)
- [Calibration](calibration-design)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Logs & Decisions
Records of what we chose and why.
<br><br>
- [Open Decisions](OPEN_DECISIONS)
- [Design Log](DESIGN_LOG)
- [ADR 001: Scoring Strategy](ADR-001-scoring-strategy)
- [ADR 002: Calibration Method](ADR-002-calibration-method)

</td>
<td width="50%" valign="top">

### Diagrams & Research
Visuals and testing plans.
<br><br>
- [System Overview](system-overview)
- [Nonconformity Scorer Flow](nonconformity-scorer-flow)
- [Evaluation Plan](evaluation-plan)

</td>
</tr>
</table>
