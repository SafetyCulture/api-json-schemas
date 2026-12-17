SafetyCulture API JSON schemas
==============================

JSON schemas of data structures exposed by the SafetyCulture public API.

They are useful e.g. to integrators wishing to validate data exported by the SafetyCulture API.

For more details see the SafetyCulture [developer portal](https://developer.mitti.com/).

## Schemas

All schemas follow [JSON Schema Draft-04](https://json-schema.org/) and are exported from [`index.js`](index.js):

- `audit` ([`schemas/audit.json`](schemas/audit.json)) — Public API audit JSON schema.
- `definitions` ([`schemas/definitions.json`](schemas/definitions.json)) — Common definition schemas referenced by the audit schema.
- `geometry` ([`schemas/geometry.json`](schemas/geometry.json)) — GeoJSON geometry schema used for audit location properties.

## Usage

```sh
npm install @safetyculture/api-json-schemas
```

```js
const safetyCultureApiJsonSchemas = require('@safetyculture/api-json-schemas');

// Outputs the audit public JSON schema
console.log(safetyCultureApiJsonSchemas.audit);

// Outputs common definition schemas used in the audit public JSON schema
console.log(safetyCultureApiJsonSchemas.definitions);

// Outputs the geometry schema used to represent audit location properties
console.log(safetyCultureApiJsonSchemas.geometry);
```

## Validation example

Install `jsonschema` (`npm install jsonschema`) and add a file to your project that exposes a validator like this:

```js
const Validator = require('jsonschema').Validator;
const publicApiJsonSchema = require('@safetyculture/api-json-schemas');

function createValidator() {
  const validator = new Validator();

  const SUB_SCHEMAS = [
    publicApiJsonSchema.definitions,
    publicApiJsonSchema.geometry
  ];

  SUB_SCHEMAS.forEach((subSchema) => {
    validator.addSchema(subSchema);
  });

  return validator;
}

/**
 * Checks if 'doc' is in a valid API audit JSON format.
 *
 * @param doc {Object} to check
 * @param options {Object} see the jsonschema npm package for configuration options
 * @return {ValidatorResult} the result of validation against the schema (see the jsonschema npm package for details)
 */
module.exports = function validate(doc, options) {
  if (!doc || typeof doc !== 'object') {
    throw new Error('Input to API schema validation function is not an object');
  }

  const validator = createValidator();
  return validator.validate(doc, publicApiJsonSchema.audit, options);
};
```