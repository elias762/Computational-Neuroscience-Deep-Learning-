# Lead Prioritisation: Neural Decision System
## 5-Slide Board Update | COO / Senior Operations Leadership
### Time: 5-minute explanation

> **Recommendation:** Deploy the neural scoring model in parallel with the current manual process for 30 days. Based on historical back-testing, the model improves lead-to-conversion alignment and reduces time-to-contact for high-value prospects.

> **Companion visual:** See `infographic-relu-lead-prioritisation.svg` for the one-page technical reference accompanying this presentation.

---

## SLIDE 1 — PROBLEM

### Lead Inflow Exceeds Sales Capacity

**Key Points**

- Sales attention is a finite, high-cost resource
- Leads differ significantly in behavioural intent and economic value
- Response speed directly affects conversion probability
- Manual prioritisation is inconsistent and does not scale

**Core Message**
A structured prioritisation mechanism is required to allocate sales capacity where it generates the highest return.

**Visual** *(see companion SVG for rendered version)*
Lead funnel narrowing to limited sales capacity. Wide top (all inbound leads) tapering to narrow bottom (available sales bandwidth). Colour gradient from grey (unqualified) to green (high-priority).

---

## SLIDE 2 — HOW THE MODEL COMPUTES

### Neural Network as a Decision System

**Key Points**

- **Inputs:** website engagement signals and firm size
- **Hidden units** compute linear combinations of input features
- **ReLU gates** (Rectified Linear Unit: `f(x) = max(0, x)`) activate only relevant decision components — if a signal is below threshold, the gate outputs zero; above threshold, it passes the signal through
- **Output:** continuous priority score on a 0-1 scale

**Core Message**
The model implements conditional decision logic. Each lead receives a score determined by which combination of decision rules its input profile activates.

**Visual**
Simple neural network diagram:

```
[Engagement] ──┐
                ├──► [ h1 (ReLU) ] ──┐
[Firm Size]  ──┤    [ h2 (ReLU) ] ──┼──► [ Priority Score: 0-1 ]
                └──► [ h3 (ReLU) ] ──┘
```

Two input nodes on the left, three hidden nodes (labelled ReLU) in the centre, one output node on the right. Connections shown as weighted lines.

---

## SLIDE 3 — ReLU REGIONS

### Decision Regimes in the Input Space

**Key Points**

- ReLU activation functions partition the input space into distinct regimes
- Different activation patterns apply different scoring rules within each regime
- Regime boundaries are learned from data — they reflect operationally meaningful segmentation

**Regions**

| Region | Engagement | Firm Size | Priority | Rationale |
|--------|-----------|-----------|----------|-----------|
| A | Low | All sizes | Low | Behavioural intent insufficient regardless of firm size |
| B | High | Small | Moderate | Interest present, limited deal value |
| C | High | Large | Highest | Strong intent and high value potential |

**Core Message**
The model does not apply a single rule to all leads. It learns where different rules should apply and activates them conditionally.

**Visual**
2D region diagram. X-axis: Website Engagement. Y-axis: Firm Size. Three regions divided by straight boundary lines with colour shading (red = low, amber = moderate, green = highest priority).

---

## SLIDE 4 — WHY DEPTH HELPS

### Depth Enables More Nuanced Decisions

**Key Points**

- Shallow models (1 layer) create a limited number of decision regions
- Deep models compose features hierarchically across layers
- This captures complex interaction patterns between engagement and firmographic signals
- Result: improved segmentation accuracy and prioritisation precision

**Layer Progression**

| Layer | Function |
|-------|----------|
| Layer 1 | Detect engagement patterns |
| Layer 2 | Combine behavioural and firmographic signals |
| Layer 3 | Identify high-value opportunities |

**Core Message**
Depth increases the representational capacity of the decision system, enabling it to distinguish more operationally meaningful lead segments.

**Visual**
Stacked layers or progressive filters showing refinement. Each layer is wider/deeper than the last, representing increasing complexity of the features being composed.

---

## SLIDE 5 — RISKS & NEXT STEPS

### Deployment Considerations

**Key Points**

- **Input noise:** Engagement signals may be noisy, incomplete, or inconsistent across channels
- **Manipulability:** Firm size is an imperfect proxy for deal value; engagement metrics can be gamed
- **Interpretability:** Model decisions should remain auditable — regime boundaries can be inspected
- **Drift:** Model performance should be monitored as lead behaviour evolves over time

**Next Steps**

| Step | Action |
|------|--------|
| 1 | Validate model on historical conversion data |
| 2 | Run parallel scoring alongside current process for 30 days |
| 3 | Establish monitoring dashboard for score distribution and conversion rates |
| 4 | Define escalation protocol for edge cases near regime boundaries |
| 5 | Schedule quarterly model review and recalibration |

**Expected Outcomes (to be validated during parallel run)**

| Metric | Baseline (manual) | Target (model-assisted) |
|--------|-------------------|------------------------|
| Time-to-contact (high-value leads) | Variable | Reduced by prioritisation |
| Sales capacity utilisation | Unstructured | Allocated by priority regime |
| Prioritisation consistency | Operator-dependent | Systematic and auditable |

**Core Message**
The model provides a structured, auditable mechanism for lead prioritisation. Phased deployment with parallel validation mitigates risk. Success metrics will be confirmed during the 30-day parallel run.

---

*Neural networks implement piecewise linear decision rules across regions of the input space.*
