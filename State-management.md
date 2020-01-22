## Introduction

For the concept it was necessary to enter data on different screens from which a result must then come. This means that on every screen the state of a variable must be able to be adjusted and retrieved on another screen.

Because I use Nuxt.js it is possible to realize this through vuex. Vuex is a state management pattern + library that enables me to keep track of the state of variables.

## Setting up the store

To get started with vuex within Nuxt you just have to create an index.js file within the store folder of the project. Within this store you place all states, getters, actions and mutations. The syntax of Nuxt requires that you add these above-mentioned attributes to the store as constants and the state als an arrow function like this: 

```js
export const state = () => ({

)}

export const mutations = {

}
```

When you have done this, the store is available for all components. It is possible to divide the store into different files in a modular way. But because this is a small project I chose to save everything within the index.js

## Changing states

Now that the setup of the store is ready I can add states that I want to collect to make a calculation later.

```js
export const state = () => ({
    //Debt values
    loanValue: 0,
    prevDuration: 0,
    duration: 0,
})
```

I will need the above states later to make a total calculation of the final study debt of the user.

For this wiki I'll take changing the state of a range slider as an example. On the screen below the user can indicate how much he / she borrows per month by means of a range slider

![Schermafbeelding 2020-01-22 om 10 29 29](https://user-images.githubusercontent.com/45428822/72882000-23519700-3d02-11ea-9339-63e37682e570.png)

The result of the slider is shown below by means of a v-model. My goal is to store the value of the v-model in the store. Every time the v-model value changes, there must therefore be a change in the state.

```js
<range-slider
   class="slider"
   min="0"
   max="1000"
   step="10"
   v-model="loanNumber"
   @change="loanNumberHandler"
>
</range-slider>
```

I keep track of the change of the slider by means of the @change. This calls a function calles `loanNumberHandler`. This function triggers a action `setLoan` in the store and gives it the value of the v-model. (see code below)

_Component_
```js
methods: {
        loanNumberHandler() {
            this.$store.dispatch('setLoan', this.loanNumber)
        }
    }
```

_Store_
```js
setLoan({commit}, value) {
        commit('loanMutation', value)
    }
```

This action commits the mutation called `loanMutation`. A mutation is a function that changes the state. In this case I wrote it like an arrow function. It takes the state (in this case "loanValue") and gives it the value that was passed on by the action. (see code below)

```js
loanMutation: (state, value) => (state.loanValue = value),
```
This is how I changed the state for most states in the store

## Using state in data visualisation

After completing the 3 different states, I can use a small calculation to show the probable study debt of the user. This study debt is above the study debt of the average student. The bubble becomes larger or smaller depending on the difference between the 2 amounts. (See image below)

![Schermafbeelding 2020-01-22 om 10 54 11](https://user-images.githubusercontent.com/45428822/72884219-1171f300-3d06-11ea-97b4-17c227b95238.png)

To make the calculation, I have written a function that performs a calculation with the values ​​of the store

To reach the different values, I use `this.$store` to retrieve the values. The function returns the final calculation that I then return in a span. (see code below)

```js
    computed: {
        debtCalc() {
            return (this.$store.state.prevDuration + this.$store.state.duration) * this.$store.state.loanValue
        }
    }
```

```html
<span class="text-bigger">&euro;{{debtCalc}}</span>
```

I determine the size of the bubbles by means of a v-if statement. This takes the values ​​from the store and checks whether the value is higher or lower than the average study debt. (see code below)


```html
<div class="debt-circle-smaller" v-if="(this.$store.state.prevDuration + this.$store.state.duration) * this.$store.state.loanValue < 13100">
    <span class="text-smaller">&euro;{{debtCalc}}</span>
</div>
<div class="debt-circle-bigger" v-if="(this.$store.state.prevDuration + this.$store.state.duration) * this.$store.state.loanValue > 13100">
    <span class="text-bigger">&euro;{{debtCalc}}</span>
</div>
```