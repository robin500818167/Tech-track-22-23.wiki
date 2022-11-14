# D3 

Ik heb gekozen voor [deze barchart](https://d3-graph-gallery.com/graph/barplot_basic.html).

Om mijn eigen informatie hier in te zetten ging wat minder soepel. Vanuit mijn API wilde ik in plaats van time, time-array gebruiken, maar ik kon die informatie er niet inzetten omdat hij bleef vallen over het streepje. Morgen hoop ik tijdens de les hier wat hulp bij te krijgen

```
var dataCount = [];
newdata.forEach(e => dataCount[e.availability.time] = dataCount[e.availability.time] ? dataCount[e.availability.time] + 1 : 1);
dataCount = Object.keys(dataCount).map(e => {return {key:e, count:dataCount[e]}});

const chartWidth = 700
const chartHeight = 800

const value = 1

// set the dimensions and margins of the graph
const margin = {top: 30, right: 30, bottom: 70, left: 60},
    width = 460 - margin.left - margin.right,
    height = 400 - margin.top - margin.bottom;

// append the svg object to the body of the page
const svg = d3.select("#bars")
  .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
  .append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);

// X axis
const x = d3.scaleBand()
  .range([ 0, width ])
  .domain(dataCount.map(d => d.key))
  .padding(0.2);
svg.append("g")
  .attr("transform", `translate(0, ${height})`)
  .call(d3.axisBottom(x))
  .selectAll("text")
    .attr("transform", "translate(-10,0)rotate(-45)")
    .style("text-anchor", "end");

// Add Y axis
const y = d3.scaleLinear()
  .domain([0, 50])
  .range([ height, 0]);
svg.append("g")
  .call(d3.axisLeft(y));

// Bars
svg.selectAll("mybar")
  .data(dataCount)
  .join("rect")
    .attr("x", d => x(d.key))
    .attr("y", d => y(d.count))
    .attr("width", x.bandwidth())
    .attr("height", d => height - y(d.count))
    .attr("fill", "#69b3a2")
```