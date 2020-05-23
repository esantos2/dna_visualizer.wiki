Welcome to the dna_visualizer wiki!

[Live Site](https://arctive.github.io/dna_visualizer/)

## Summary
This app will allow users to visualize a random DNA sequence. There will be two main visuals, 
the overall DNA segment and the composition of the segment. Users can select different regions to view 
or toggle to view specific DNA bases. The composition will be a side component to the main segment, and 
will display a dynamic bar graph of the bases in the segment and what amino acids they encode.

## Technologies
- JavaScript for main logic
- CSS and JS canvas for main visual interactions
- D3.js for dynamic bar charts
- Three.js for 3D modelling

## MVP list
1. Users can generate a random DNA sequence
2. Users can select specific regions and toggle specific bases to view
3. Bar graphs analyze the selected region to show base composition
4. Bar graph changes while the selected region changes
5. (Bonus) User can choose to visualize the amino acid chain, which presents as 
    a movable object in the canvas that builds/breaks down as the selected region changes

## Implementation timeline
* Day 1: Gather data for amino acids / base pair relations, setup project
* Day 2: Begin main DNA visual region, add ability to select specific region
* Day 3: Add side chart for dynamic base analysis
* Day 4: Add filters to toggle bases
* Day 5: Extra styling, begin extra amino acid chain visual (time permitting)