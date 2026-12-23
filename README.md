# Mice Monohybrid Cross

A standalone NetLogo Web model of Mendelian inheritance in mouse coat color, adapted from the CTSI Mendelian Inheritance curriculum (CT-STEM, Northwestern University). This repository preserves the original model interface and behavior, with the parent-reference and offspring-counting bug fixes applied. It does not include later genotype selectors or the cumulative-ratio chart.

## Files

- `index.html` — playable NetLogo Web model.
- `mice_monohybridcross_2.nlogo` — editable NetLogo Desktop source.

## Bug fixes included

- Model procedures verify that both parent references still point to live turtles before using them.
- Offspring counts are incremented as each offspring is created, so counts remain cumulative when offspring agents are removed between trials.
- The experiment completion flag is set after the full experiment loop.
- Ratio monitors use cumulative offspring counts and handle a zero light-offspring denominator.

## Run online

After GitHub Pages is enabled for the `main` branch at the repository root, open `https://pranav-magdum.github.io/mice-monohybrid-cross-original/`.

## Source

Based on the CTSI Mendelian Inheritance model: https://sites.google.com/view/ctsi/models/mendelian-inheritance
