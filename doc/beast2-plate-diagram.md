# Generate an interactive D3 plate diagram from a BEAST2 XML

Create an interactive plate notation diagram (D3.js, self-contained HTML) that visualizes the Bayesian graphical model specified in a BEAST2 XML file. Nodes are draggable and show tooltips with parameter details and XML references.

## Arguments

The user should provide:
- Path to the BEAST2 XML file
- (Optional) output HTML file path (default: same directory, `<xmlname>_model.html`)

If the XML path is not provided, ask for it.

## Step 1: Parse the XML

Read the BEAST2 XML and extract:

1. **State parameters** — all `<parameter>` and `<stateNode>` elements inside `<state>`:
   - `id`, `spec`, initial `value`, `dimension`, `lower`/`upper` bounds
   - Identify the network stateNode (`SimulatedCoalescentWithPlamidsNetwork` or similar)
   - Identify tree stateNodes (`beast.base.evolution.tree.Tree`)

2. **Distributions** — parse `<distribution id="posterior">` recursively:
   - **Likelihood**: find `TreeLikelihood`/`ThreadedTreeLikelihood` elements → extract which tree, data, siteModel, branchRateModel each uses
   - **Prior (network)**: find `CoalescentWithPlasmids` or `CoalescentWithReassortment` → extract `populationModel`, `plasmidTransferRate`/`reassortmentRate`, `networkIntervals`
   - **Parameter priors**: find `<prior>` or `<distribution spec="...Prior">` elements → extract parameter reference and prior distribution (LogNormal, Exponential, OneOnX, etc.)

3. **Substitution models** — for each `SiteModel`:
   - Substitution model type (HKY, GTR, JC69, etc.) and its parameters (kappa, rates, frequencies)
   - Gamma categories and shape parameter
   - Mutation rate parameter

4. **Clock models** — `StrictClockModel` or `UCRelaxedClockModel`:
   - Clock rate parameter
   - Whether shared across segments or segment-specific

5. **Segment structure** — identify which alignments/trees are chromosome vs plasmid:
   - Look at `<data>` elements for alignment IDs
   - Look at tree IDs and how they map to segments
   - Check `plasmidTaxonSet` for partial taxon sets

6. **MCMC type** — `MCMC` vs `CoupledMCMC` and chain length

## Step 2: Classify nodes for the diagram

Assign each extracted element to one of these node types:

| Type | Visual | Description |
|------|--------|-------------|
| `hyperprior` | Rounded rectangle | Fixed prior distributions |
| `latent` | Open circle | Estimated parameters |
| `network` | Double circle | The phylogenetic network |
| `observed` | Shaded circle | Observed data (alignments) |

Group nodes into layers:
- **Layer 1 (top)**: Hyperpriors on top-level parameters
- **Layer 2**: Top-level parameters (Nₑ, ρ, clock rate r)
- **Layer 3**: Network 𝒩
- **Layer 4 (inside plate)**: Segment trees, segment-specific parameters, their priors
- **Layer 5 (inside plate, bottom)**: Observed data Dₛ

Identify which nodes go inside the plate (segment-replicated elements):
- Segment trees (Tₛ)
- Segment-specific substitution parameters (κₛ, αₛ, πₛ, μₛ)
- Their priors
- Observed alignments (Dₛ)

Parameters shared across segments (e.g., clock rate) go **outside** the plate.

## Step 3: Determine edges

Draw directed edges following the generative model:
- Hyperprior → parameter it governs
- Nₑ → 𝒩
- ρ → 𝒩
- 𝒩 → Tₛ (tree extracted from network)
- Tₛ → Dₛ
- All substitution/clock parameters → Dₛ
- Shared parameters outside plate → Dₛ (arrow crosses plate boundary)

## Step 4: Compute layout

Use a grid-based layout with these defaults (adjust for number of parameters):
- **Width**: 820px, **Height**: 780px (scale up if many parameters)
- **Node radius**: 24px
- **Vertical spacing**: ~80-120px between layers
- **Horizontal spacing**: ~120-160px between nodes in same layer
- Center each layer horizontally

Position the plate rectangle with 25px padding around all plate-interior nodes.

## Step 5: Generate the HTML

Create a self-contained HTML file using the template structure below. Key features:

### Node rendering
- **Hyperpriors**: `<rect>` with rounded corners, white fill, gray stroke
- **Latent parameters**: `<circle>` with white fill, dark stroke
- **Network**: double `<circle>` (outer + inner)
- **Observed data**: `<circle>` with gray fill

### Edges
- `<line>` elements with arrowhead markers
- Offset endpoints from node boundaries so arrows don't overlap shapes

### Drag behavior (D3 drag)
```javascript
const drag = d3.drag()
  .on("start", function(event, d) {
    d3.select(this).raise().style("cursor", "grabbing");
  })
  .on("drag", function(event, d) {
    d.x = event.x;
    d.y = event.y;
    d3.select(this).attr("transform", `translate(${d.x},${d.y})`);
    updateEdges();   // recompute all edge endpoints
    updatePlate();   // refit plate rectangle around plate nodes
  })
  .on("end", function(event, d) {
    d3.select(this).style("cursor", "grab");
  });
```

### Tooltips
On hover, show:
- Parameter name and role in the model
- Prior distribution or description
- Corresponding XML `id` or `spec`
- Highlight connected edges in blue, dim others

### Plate
- Dashed rectangle that auto-fits around plate-interior nodes
- Label in bottom-right: `s ∈ {seg1, seg2, ...}` using actual segment names

### Legend
Fixed position (bottom-right or right side) showing all node types.

### Edge highlighting
On node hover, connected edges turn blue, others dim. Reset on mouseout.

## Step 6: Write and verify

1. Write the HTML file to the output path.
2. Open it in the browser with `xdg-open` (Linux) or `open` (macOS).
3. Confirm with the user that it renders correctly.

## Reference implementation

See `coalPT_model.html` in this project for a working example with the Flexneri empirical dataset. Key structural patterns:
- Edges and plate are updated via `updateEdges()` and `updatePlate()` functions called on every drag tick
- Draw layers in order: plate (background) → edges → nodes (foreground)
- Use `node-shape` CSS class on the primary shape element for consistent hover/highlight styling
- `measureText()` helper for sizing hyperprior rectangles to fit their labels

## Adapting to different XML structures

- **Multiple plasmids**: add one ρⱼ node per plasmid transfer rate, expand plate label to list all segments
- **Relaxed clock**: replace single `r` node with `ucld.mean` and `ucld.stdev`, add branch-rate parameters
- **Skygrid/Skygrowth**: replace constant Nₑ with a vector node and its smoothing prior (σ)
- **No network (standard tree)**: omit 𝒩 node, connect population model directly to tree
- **Multiple clock rates**: one clock rate per segment, move inside plate
