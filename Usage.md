# Query builder component
The query builder component will permit to user to build its request by defining some filters.

## Usage
```JS
<script setup>
import { ref } from "vue";

const filter = ref({});
</script>

<template>
  <Builder model="user" v-model="filter"/>
</template>
```

## Props
|key|type|required|default|description
|-|-|-|-|-
|modelValue|object|true|-| The query to build (use `v-model`). Given object will be updated when user will make changes.<br/>More information on filter format [here](Query-filter-format).
|model|string|true|-| The model name
|allowReset|boolean|false|true| Display a button to permit user to reset query to original state.
|computedScopes|object|false|-| Build and inject filters in query.<br />More information [here](Usage#computed-scopes).
|allowedProperties|object|false|-| Restrict allowed properties that may be part of query.<br />More information [here](Usage#allowed-properties).
|allowedScopes|object|false|-| Restrict allowed scopes that may be part of query.<br />More information [here](Usage#allowed-scopes).
|allowedOperators|object|false|-| Restrict allowed operators that may be part of query.<br />More information [here](Usage#allowed-operators).
|displayOperator|boolean or object|false|true| Display operators. More information [here](Usage#display-operator).
|userTimezone|string|false|UTC| Display time in given timezone and time inputs are considered in given timezone.
|requestTimezone|string|false|UTC| Timezone to use when requesting server.
|deferred|number|false|1000| Time to wait after a user input to compute the query.
|id|string|false|-| The html element id.

### Computed scopes
Let's take an example to understand what a computed scope is. For example, we would like users to be able to search for others users by filtering them by first name, last name or email by typing a single text input. The computed scope are meant for that!

A computed scope look like : 
```JS
{
  id: "quick_search",
  name: "quick search",          // only if you don't manage i18n
  translation: (locale) => {...} // only if you manage i18n
  type: "string",
  useOperator: true,
  computed: (value) => {...},
}
```
|key|type|required|description
|-|-|-|-
|id|string|true| the unique identifier of computed scope
|name|type|false|the scope name to display if you don't manage i18n
|translation|function|false|function that must return the localized scope name according 'locale' parameter (if you manage i18n)
|type|string|true|determine the input to display
|useOperator|boolean|false|display or not operators
|computed|function|false|function that must return a filter usable when request server (first parameter is the typed value, second is the chosen operator)

Computed scope must be associated to a model when passing through props.

Example:
```JS
<script setup>
function computeQuickSearch(value, operator) {
  return {
    type: "group",
    operator: "or",
    filters: [
      { property: "first_name", operator: 'like', value: value },
      { property: "last_name", operator: 'like', value: value },
      { property: "email", operator: 'like', value: value },
    ],
  };
}
</script>
<template>
  <Search 
    :model="user" 
    :computed-scopes="{
      user: [
        {
          id: 'quick_search',
          translation: (locale) => locale == 'fr' ? 'recherche rapide' : 'quick search',
          type: 'string',
          computed: computeQuickSearch,
        },
        ...
      ],
      organization: [...],
    }"
    ...
  />
</template>
```

### Allowed properties
Restrict allowed properties that may be part of query.
```JS
  <Search 
    :model="user" 
    :allowed-properties="{
      user: ['last_name', 'birth_date'],
      organization: ['company_name', 'address'],
    }"
    ...
  />
```
### Allowed scopes
Restrict allowed scopes that may be part of query.
```JS
  <Search 
    :model="user" 
    :allowed-scopes="{
      user: ['my_user_scope'],
    }"
    ...
  />
```
### Allowed operators
Restrict allowed operators that may be part of query. This prop will override the plugin setting [allowedOperator](Plugin-initialization#allowed-operators)
```JS
  <Search 
    :model="user" 
    :allowed-operators="{
      group: ['or'],
      relationship_condition: ['has'],
      condition: {
        basic: ['=', '<>'],
        string: ['=', '<>', 'like', 'not_like'],
      },
    }"
    ...
  />
```

### Display operator
By default operators are displayed but you can define if you want to display operators or not. For example if you want to allow only operator `and` for group filters, there's no need to display the operator.

You can simply disable all operators :
```JS
<Builder :display-operator="false" />
```
Or you can disable operators by filter type :
```JS
// disable only group operators
<Builder :display-operator="{ group: false, condition: true, relationship_condition: true }" />
```

## Events
### Computed
A `computed` event is triggered when user update query filter (the event is deferred according `deferred` props). The computed filter format may be different than the original filter. It is the computed filter that will be used when requesting server. The computed filter is given to the event listener as first parameter.
```JS
<Builder @computed="(computedFilter) => handle(computedFilter)" />
```

# Collection component
The collection component will display data fetched.

## Usage
```JS
<script setup>
</script>

<template>
  <Collection model="user" :columns="['first_name', 'last_name']" :limit="20" :direct-query="true"/>
</template>
```

## Props
|key|type|required|default|description
|-|-|-|-|-
|model|string|true|-| The model name
|columns|array|true|-| Columns to display in collection table.<br />More information [here](Usage#columns).
|filter|object|false|-| The filter to apply when requesting server.
|directQuery|boolean|true|-| Request server and display results when component is mounted.
|limit|integer|true|-| The count limit of fetched items
|offset|string|false|0| The offset of items to fetch
|quickSort|boolean|false|true| Display quick sort (permit to sort results when click on collection column header).
|postRequest|function|false|-| Function called just after querying server (permit to modify fetched items).
|allowedCollectionTypes|array|false|['pagination']| Determine if collection is paginated or with infinite scroll. Allowed values are `pagination` and `infinite`. if both are given, user will be able to switch from one to the other.
|displayCount|boolean|false|-| Display total items count that match query.
|editColumns|boolean|false|-| Allows users to define the columns they want to display.
|userTimezone|string|false|UTC| Display time in given timezone and time inputs are considered in given timezone.
|requestTimezone|string|false|UTC| Timezone to use when requesting server.
|requester|function or object|false|-| permit to override requester defined in global plugin configuration.
|id|string|false|-| The html element id.

### Columns
Columns to display in collection table. Each array element may be string (a property name) or an object that contains some information.

When element is an object it may contain following values:
|key|type|required|description
|-|-|-|-
|id|string|false| A property identifier. The property may be a property of the requested model or a property of nested objects.
|label|string or function|false| By default column take the name of the targeted property, but you can set a specific column label. Use a function if you manage i18n (first parameter is the current locale)
|order|string|false| possible values are `asc` or `desc`. If specified the column will be ordered according given value.
|renderer|string, object or function|false| The renderer that will display cell value. it might be a component or a callback.
|onCellClick|function|false| function called on cell click

Example:
```JS
const columns = [
  'first_name',
  {
    id: 'last_name',
    order: 'asc',
    label: (locale) => locale == 'fr' ? 'nom génial' : 'awesome name',
    renderer: 'last-name-component',
  },
  {
    id: "birth_date",
    onCellClick: (value, row, property, event) => {
      event.stopPropagation();
      console.log("cell click", value);
    },
  },
  {
    id: "company",
    onCellClick: (value, row, property, event) => {
      event.stopPropagation();
      router.push(`/companies/${value.id}/overview`);
      // router.push(`/companies/${row[property+'.id']}/overview`); if flattened
    },
  },
  "company.address",
  "company.headquarter.address",
  "best_friend",
  {
    label: 'full name',
    renderer: (cellValue, rowValue, property) => rowValue.last_name + rowValue.first_name,
  },
];
```
#### Columns and relationships
When a column contains a property that is a relationship (`has_one` or `belongs_to`), the column value will contain `primary_identifiers` of the corresponding model. for example in previous example, The `company` column would contain the brand name of the company and the `friend` column would contain first name and last name of the person (if there are no `primary_identifiers` defined, the `id` will be displayed). As you can see in the previous example, the item id is fetched from the server too, so it is very convenient to route user on a specific resource.

## Events
### Row click
The `row-click` event is triggered on collection row click.
* The current row item is injected as first parameter.
* The html event is injected as second parameter.
```JS
<Collection /* ... */ @row-click="(item, e) => handleRowClick(item, e)" />
```
### Export
The `export` event is triggered on export button click. The export button is displayed only if there is a given event listener. 
```JS
<Collection /* ... */ @export="exportToExcel" />
```

# Search component
The search component combine both previous components. That permit you to load the search very easily with only one component.

## Usage
```JS
<script setup>
</script>

<template>
  <Search model="user" :columns="['first_name', 'last_name']" :limit="20"/>
</template>
```

## Props
|key|type|required|default|description
|-|-|-|-|-
|model|string|true|-| The model name
|allowReset|boolean|false|true| Display a button to permit user to reset query to original state.
|computedScopes|object|false|-| Build and inject filters in query.<br />More information [here](Usage#computed-scopes).
|allowedProperties|object|false|-| Restrict allowed properties that may be part of query.<br />More information [here](Usage#allowed-properties).
|allowedScopes|object|false|-| Restrict allowed scopes that may be part of query.<br />More information [here](Usage#allowed-scopes).
|allowedOperators|object|false|-| Restrict allowed operators that may be part of query.<br />More information [here](Usage#allowed-operators).
|displayOperator|boolean or object|false|true| Display operators. More information [here](Usage#display-operator).
|userTimezone|string|false|UTC| Display time in given timezone and time inputs are considered in given timezone.
|requestTimezone|string|false|UTC| Timezone to use when requesting server.
|manually|boolean|false|true| If true user must click on a button to request server with new filter. Otherwise the server is requested automatically after user update.
|deferred|number|false|1000| Time to wait after a user input to request server (only if manually is false).
|columns|array|true|-| Columns to display in collection table.<br />More information [here](Usage#columns).
|filter|object|false|-| The filter to apply when requesting server.<br/>More information on filter format [here](Query-filter-format).
|directQuery|boolean|false|true| Request server and display results when component is mounted.
|limit|integer|true|-| The count limit of fetched items
|offset|string|false|0| The offset of items to fetch
|quickSort|boolean|false|true| Display quick sort (permit to sort results when click on collection column header).
|postRequest|function|false|-| Function called just after querying server (permit to modify fetched items).
|allowedCollectionTypes|array|false|['pagination']| Determine if collection is paginated or with infinite scroll. Allowed values are `pagination` and `infinite`. if both are given, user will be able to switch from one to the other.
|displayCount|boolean|false|-| Display total items count that match query.
|editColumns|boolean|false|-| Allows users to define the columns they want to display.
|requester|function or object|false|-| permit to override requester defined in global plugin configuration.

## Events
### Row click
More details [here](Usage#row-click).
### Export
More details [here](Usage#export).
### Computed
More details [here](Usage#computed).
### Updated
The `updated` event is triggered when query filter is modified. The new filter is injected as first parameter.