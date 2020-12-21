# Comparison of some differences in generators

**Symbols:**

- ✅ = correct
- ☑️ = correct but opinionated
- ⛔ = needs improvements
- ❌ = invalid

**Table of contents:**

- [The "case" of the interface property name](#the-case-of-the-interface-property-name)
- [Dictionary with array items](#dictionary-with-array-items)
- [Array of dictionaries with array items](#array-of-dictionaries-with-array-items)


---

## The "case" of the interface property name

_Definition:_

```
  Pet:
    type: object
    required:
      - pet_type
    properties:
      pet_type:
        type: string
```

✅ **API Client generator**:

- Obeys the name case as specified

```ts
export interface Pet {
  pet_type: string;
}
```

❌ **Swagger Editor generator**:

- Converts the name case to camelCase

```ts
export interface Pet {
  petType: string;
}
```

---

## Dictionary with array items

_Definition:_

```
  interfaceWithDictionaryOfArraysOfNumbers:
    type: object
    required:
      - dicOfNumberArrays
    properties:
      dicOfNumberArrays:
        additionalProperties:
          type: array
          items:
            type: number
```

✅ **API Client generator**:

- Strictly types the dictionary items as an array of numbers

```ts
export interface InterfaceWithDictionaryOfArraysOfNumbers {
  dicOfNumberArrays: { [key: string]: number[] };
}
```

⛔ **Swagger Editor generator**:

- Doesn't recognize the dictionary nor that the items are an array

```ts
export interface InterfaceWithDictionaryOfArraysOfNumbers {
  dicOfNumberArrays: any;
}
```

---

## Array of dictionaries with array items

_Definition:_

```
  interfaceWithArrayOfDictionariesOfArrayOfRights:
    type: object
    properties:
      foo:
        type: array
        items:
          additionalProperties:
            type: array
            items:
              $ref: '#/definitions/right'
```

✅ **API Client generator**:

- Strictly types the dictionary items as an array of Rights

```ts
export interface InterfaceWithArrayOfDictionariesOfArrayOfRights {
  foo?: { [key: string]: Right[] }[];
}
```

⛔ **Swagger Editor generator**:

- Only recognizes that the property is an array

```ts
export interface InterfaceWithArrayOfDictionariesOfArrayOfRights {
  foo?: Array<any>;
}
```

---
