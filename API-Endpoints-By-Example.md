## Vocabularies

> Get a list of vocabularies.

### List **vocabularies**

Sorting Properties: `id`, `name` and `label`.

```
/vocabularies
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 1,
        "name": "base_indicator",
        "label": "Base Indicator"
    },
    {
        "id": 2,
        "name": "theme",
        "label": "Theme"
    }
]
```
</details>

---

## Terms

> Get the list of themes for indicators (https://data.worldbank.org/indicator?tab=featured)
```/terms?vocabulary='vocabulary_theme'```

### List **terms**

Sorting Properties: `id`, `name` and `label`.

- Filter by vocabulary name.
```
/terms?vocabulary.name=theme
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 256,
        "name": "education",
        "label": "Education"
    },
    {
        "id": 257,
        "name": "food",
        "label": "Food"
    },
    ...
]
```
</details>

---
> For one theme, get the list of "base indicators" (https://data.worldbank.org/topic/aid-effectiveness?view=chart) ```/term?parent='@term_nutrition'```
>> This would get all terms that are children of the "nutrition" term. Instead the call below filters by both: vocabulary and parent term.

- Filter by vocabulary name.
- Filter by parent term's name.
```
/terms?vocabulary.name=base_indicator&parent.name=nutrition
```

See previous response.

---
> For one indicator, get the "base indicator". `/indicator?id='indicator_aid_workers_kidnapped_per_year_country_mali'` Result would be in the response, "terms" field. *Is there a way to get from terms only the values that belong to `vocabulary_base_indicator`?*

- Embed vocabulary
- Filter by indicator ID.
- Filter by vocabulary name.
```
/terms?indicators[]=2931&vocabulary.name=base_indicator&with[]=vocabulary
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 264,
        "name": "acutely_malnourished_children",
        "label": "Acutely Malnourished Children",
        "vocabulary": {
            "name": "base_indicator",
            "label": "Base Indicator"
        }
    }
]
```
</details>

---

## Indicators
> For one indicator of one country, get all the historic values and dates ([WB sample](https://data.worldbank.org/indicator/DT.ODA.ODAT.CD?locations=AF&view=chart)) a)  `/indicator?id='indicator_afghan_refugees_in_turkey_country_afghanistan: '&preset=history`
>> To access indicators directly, use their numeric IDs. Fixture references, which begin with `@`, are only labels used by the fixture-loading library.

### Get one **indicator** by ID
```
/indicators/42
```

<details><summary>Sample Response</summary>

```json
{
    "id": 3048,
    "name": "Civilians Injured (per year)",
    "organization": "UNAMA",
    "country": "/countries/afg"
}
```
</details>

---

- Embed all values
```
/indicators/42?with[]=values
```

<details><summary>Sample Response</summary>

```json
{
    "id": 3048,
    "name": "Civilians Injured (per year)",
    "organization": "UNAMA",
    "values": [
        {
            "id": 20534,
            "date": "2009-12-31T00:00:00+00:00",
            "value": 3566,
            "sourceUrl": "https://m.reliefweb.int/report/340215"
        },
        {
            "id": 20535,
            "date": "2010-12-31T00:00:00+00:00",
            "value": 4343,
            "sourceUrl": "https://m.reliefweb.int/report/391212"
        },
        {
            "id": 20536,
            "date": "2011-12-31T00:00:00+00:00",
            "value": 4507,
            "sourceUrl": "https://m.reliefweb.int/report/474741"
        }
    ],
    "country": "/countries/afg"
}
```
</details>

---

- Embed latest value
```
/indicators/42?with[]=values&preset=latest
```

<details><summary>Sample Response</summary>

```json
{
    "id": 3048,
    "name": "Civilians Injured (per year)",
    "organization": "UNAMA",
    "values": [
        {
            "id": 20545,
            "date": "2019-09-30T00:00:00+00:00",
            "value": 5676,
            "sourceUrl": "https://m.reliefweb.int/report/3355843"
        }
    ],
    "country": "/countries/afg"
}
```
</details>

---
> For one "base indicator", get the list of indicators, countries, latest value and date (https://data.worldbank.org/indicator/DT.ODA.ODAT.CD?view=chart) ```/indicator?terms='@term_people_in_need'&preset=latest``` *This will only return the indicator name and country, we would need to modify the call to get the values when calling ```/indicator```*
>> See (Indicator Values) section below for an example of retrieving values filtered associated with an indicator.

### List **indicators**

Sorting Properties: `id`, `name`, `organization`, `weight`, and `country.name`.

- Filter by term name.
```
/indicators?terms.name=children_in_need
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 2977,
        "name": "AWD/Cholera Cases (since Dec 2017)",
        "organization": "WHO",
        "country": "/countries/som"
    },
    {
        "id": 2978,
        "name": "AWD/Cholera Deaths (since Dec 2017)",
        "organization": "WHO",
        "country": "/countries/som"
    },
    {
        "id": 3037,
        "name": "Cholera Cases (Cumulative per year)",
        "organization": "OCHA",
        "country": "/countries/hti"
    },
    ...
]
```
</details>

---

- Embed latest value.
- Filter by term name.
```
/indicators?terms.name=health_facilities_attacks&with[]=values
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 2999,
        "name": "Chidren in Need",
        "organization": "UNICEF",
        "values": [
            {
                "id": 22848,
                "date": "2014-02-21T00:00:00+00:00",
                "value": 13612000,
                "sourceUrl": "https://m.reliefweb.int/report/639475"
            }
        ],
        "country": "/countries/cod"
    },
    {
        "id": 3002,
        "name": "Children in Need",
        "organization": "OCHA",
        "values": [
            {
                "id": 20283,
                "date": "2014-02-05T00:00:00+00:00",
                "value": 6000000,
                "sourceUrl": "https://m.reliefweb.int/report/689014"
            },
            ...
        ],
        "country": "/countries/bdi"
    },
    ...
]
```
</details>

---
> For one indicator of one country, get all the historic values and dates ([WB sample](https://data.worldbank.org/indicator/DT.ODA.ODAT.CD?locations=AF&view=chart)) a)  `/indicator?id='indicator_afghan_refugees_in_turkey_country_afghanistan: '&preset=history` b)  `/indicator?country='@country_south_sudan'&terms='@term_refugees'&preset=history` b)  `/indicator?country='@country_south_sudan'&terms='@term_refugees'&preset=history`
>
> For one country, get all the indicators, their tags and data history `/indicator?country='@country_afghanistan'&preset=history` _same comment as above_
>
> For one country, get all the indicators, tags and latest values with date and source `/indicator?country='@burundi'&preset=latest`
>
> For one country, get all the indicators, their tags and data history `/indicator?country='@country_afghanistan'&preset=history` _same comment as above_

- Embed latest value.
- Embed terms.
- Filter by term name.
- Filter by country.
```
/indicators?terms.name=civilians_injured&country.code=afg&with[]=values&with[]=terms
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 3048,
        "name": "Civilians Injured (per year)",
        "organization": "UNAMA",
        "values": [
            {
                "id": 20534,
                "date": "2009-12-31T00:00:00+00:00",
                "value": 3566,
                "sourceUrl": "https://m.reliefweb.int/report/340215"
            }
        ],
        "country": "/countries/afg",
        "terms": [
            {
                "id": 260,
                "name": "protection_and_human_rights",
                "label": "Protection and Human Rights"
            },
            {
                "id": 300,
                "name": "civilians_injured",
                "label": "Civilians - Injured"
            }
        ]
    }
]
```
</details>

## Indicator Values

### List **values**

Sorting Properties: `id`, `date`, `value`, `sourceUrl`.

- Filter by indicator ID.
```
/values?indicator=/indicators/2977
```
```
/values?indicator=2977
```

<details><summary>Sample Response</summary>

```json
[
    {
        "id": 27968,
        "date": "2018-02-18T00:00:00+00:00",
        "value": 989,
        "sourceUrl": "https://m.reliefweb.int/report/2510039",
        "indicator": "/indicators/2977"
    },
    {
        "id": 27969,
        "date": "2018-03-03T00:00:00+00:00",
        "value": 1313,
        "sourceUrl": "https://m.reliefweb.int/report/2510044",
        "indicator": "/indicators/2977"
    },
    ...
]
```
</details>

---

## Sorting

When retrieving lists, items can be sorted by certain properties exposed by the resource. Refer to the resource listing sections above for valid sorting properties. Here is an example of a request to sort **indicators** by `name` in descending order:

```
/indicators?order[name]=desc
```
