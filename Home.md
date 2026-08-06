# ConformalGuard

> Middleware that sits between an application and its language model. It scores answers for risk and decides if they pass, need review, or should be flagged. It doesn't prove an answer is true. It just catches answers that look unusual compared to trusted data.

<br>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>01 / START HERE</h4>
      <p>If you are new, read these in order:</p>
      <ol>
        <li><a href="architecture/system-architecture">System Architecture</a></li>
        <li><a href="design/scoring-design">Scoring Design</a></li>
        <li><a href="architecture/nonconformity-architecture">Scorer Architecture</a></li>
        <li><a href="design/calibration-design">Calibration</a></li>
        <li><a href="research/evaluation-plan">Evaluation Plan</a></li>
      </ol>
    </td>
    <td width="50%" valign="top">
      <h4>02 / ARCHITECTURE & DESIGN</h4>
      <p>Details on the pipeline and modules.</p>
      <ul>
        <li><a href="architecture/system-architecture">System Architecture</a></li>
        <li><a href="architecture/nonconformity-architecture">Nonconformity Scorer</a></li>
        <li><a href="design/scoring-design">Scoring Design</a></li>
        <li><a href="design/calibration-design">Calibration</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <br>
      <h4>03 / LOGS & DECISIONS</h4>
      <p>Records of what we chose and why.</p>
      <ul>
        <li><a href="OPEN_DECISIONS">Open Decisions</a></li>
        <li><a href="DESIGN_LOG">Design Log</a></li>
        <li><a href="adr/ADR-001-scoring-strategy">ADR 001: Scoring Strategy</a></li>
        <li><a href="adr/ADR-002-calibration-method">ADR 002: Calibration Method</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <br>
      <h4>04 / DIAGRAMS & RESEARCH</h4>
      <p>Visuals and testing plans.</p>
      <ul>
        <li><a href="diagrams/system-overview">System Overview</a></li>
        <li><a href="diagrams/nonconformity-scorer-flow">Nonconformity Scorer Flow</a></li>
        <li><a href="research/evaluation-plan">Evaluation Plan</a></li>
      </ul>
    </td>
  </tr>
</table>
