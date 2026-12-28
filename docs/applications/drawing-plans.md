# Drawing plans: which view to ask for

A plan is one view of the same model, and an object can have more than one plan. An application chooses which to draw. Nothing here is new in the format; it says which plan to ask for, and what the engine gives for each.

## The plan of the floor an object stands on

`Evaluated::plan_cut`, `plan_cut_height` and `plan_symbols` give the plan at the cut height of the floor plan. For a stair this is the break line, the steps below it in solid lines, and the steps above it dashed. If the plan is derived by projection (`derive.method` is `project` or `cut_or_project`, which `Evaluated::plan_projects` tells you), the application also draws the edges of the solids below the cut, seen from above, as thin lines: those are the steps below the break line.

## The plan of the floor the object arrives at

A stair that belongs to the storey below is seen from the storey above down through its opening: every step is solid, there is no break line, nothing is dashed, and the arrow points down. This is the `plan_above` representation (proposal 0057); `Evaluated::plan_above` gives it, and `plan_above_projects` is the same question as `plan_projects` for it. Ask for it when you draw the plan of the floor the stair arrives at, not for the floor it starts on.

The `opo scene` command takes this as an entry key in its scene file: `"plan": "above"` on a free object. That key belongs to the command's scene file. It is not part of the standard and no OPO object carries it.

## The edge of an opening in the floor

The slab a floor plan stands on lies below the cut, so a plan that draws only what the cut meets shows nothing of it. The edge of its openings (a stair opening) is drawn as thin lines seen from above, except where a wall stands on the slab.
