## Why Chart.js

I chose Chart.js over D3.js because I had to create multiple visualizations in a short time. In addition, I noticed that the documentation for chart.js is very clear and there is a wrapper for using chart.js within vue. This mades it easy for me to use.

## Data Visualisation

![Schermafbeelding 2020-01-22 om 11 14 41](https://user-images.githubusercontent.com/45428822/72889452-015f1100-3d10-11ea-8f37-4e4afa8cadac.png)

As mentioned, I have made several data visualizations with chart.js within this project. But for this wiki I use the visualization of the budget comparison because it uses the vuex store and the imported json.

### Vue Wrapper

To be able to use chart.js within vue, I installed a package called vue-chart.js via npm.

To be able to use chart.js with dynamic data, I have written the following javascript, which I then import into the component. By dividing these 2 files I make a distinction between the methods and the logic.

_javascript file_
```js
import { Bar, mixins } from "vue-chartjs"
const { reactiveProp } = mixins

export default{
    extends: Bar,
    mixins: [reactiveProp],
    props: {
        chartData: {
            type: Object,
            default: null
        },
        options: {
            type: Object,
            default: null
        }
    },
    mounted() {
        this.renderChart(this.chartData, this.options)
    }
}
```

_Component_
```js
import BarChart from "./BudgetCompare.js"
```

### Creating Chart

In addition to importing the javascript file, I also import the json file that contains the data of the average student

```js
import BudgetData from "../static/studentenbegroting.json"
```
I also place the javascript file with my components and I place the component in the html. (see code below)

_javascript_
```js
components: {
        BarChart
    }
```
_html_
```html
<template>
  <BarChart class="barchart" :chart-data="datacollection">
  </BarChart>
</template>
```

In data() I place all the data that the graph needs to be rendered. I also give here the total sum of all $store items and here I collect the total income and expenditure of the average student from the json with `BudgetData[1].InkomstenTotaal`.

_data_
```js
    data() {
        return {
            datacollection: null,
            loaded: false,
            income: [this.$store.state.job +
                    this.$store.state.healthCareAllowance +
                    this.$store.state.housingAllowance +
                    this.$store.state.parents +
                    this.$store.state.othersIncome
                    , BudgetData[1].InkomstenTotaal],
            expenses: [this.$store.state.tuitionFeesCost +
                    this.$store.state.housingCost +
                    this.$store.state.healthInsuranceCost +
                    this.$store.state.phoneCost +
                    this.$store.state.groceriesCost +
                    this.$store.state.clothingCost +
                    this.$store.state.leasureCost +
                    this.$store.state.othersCost
                    , BudgetData[1].UitgavenTotaal]
        }
    }
```

Within methods the structure and styling of the graph is given. The labels that are placed under the datasets are first included. The datasets are then added. With `data: this.income` the data of the income is retrieved from the data()

_methods_
```js
    methods: {
        fillData(){
            this.datacollection = {
                labels: ['jouw begroting', 'gemiddelde student'],
                datasets: [
                    {
                    label: 'inkomsten',
                    barPercentage: 1.0,
                    barThickness: 'flex',
                    maxBarThickness: 40,
                    minBarLength: 6,
                    data: this.income,
                    backgroundColor: "#99135F",
                    hoverBackgroundColor: "#99135F",
                    },
                    {
                    label: 'uitgaven',
                    barPercentage: 1.0,
                    barThickness: 'flex',
                    maxBarThickness: 40,
                    minBarLength: 6,
                    data: this.expenses,
                    backgroundColor: "#081125",
                    hoverBackgroundColor: "#081125",
                    }
                ]
            }
        }
    }
```

A bit of global styling is added to the graph under mounted(). Here, among other things, it is indicated that the Y-axis must start at 0 `Chart.defaults.scale.ticks.beginAtZero = true` and the position of the legend is determined` Chart.defaults.global.legend.position = 'bottom'`

_mounted_
```js
    mounted() {
        this.fillData()
        Chart.defaults.scale.gridLines.display = false
        Chart.defaults.global.defaultFontColor = '#fdfdfd'
        Chart.defaults.global.defaultFontFamily = "Roboto, 'Helvetica Neue', Arial, sans-serif"
        Chart.defaults.global.legend.labels.boxWidth = 12
        Chart.defaults.scale.ticks.beginAtZero = true
        Chart.defaults.global.legend.position = 'bottom'
        Chart.defaults.global.legend.align = 'start'
    }
```