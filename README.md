# india-faker

Generate Indian test data for fixtures, prototypes, and demos. The package provides region-aware names, Indian-format contact details, student records, and e-commerce data, with seedable output for repeatable tests.

[npm package](https://www.npmjs.com/package/india-faker) · [Online playground](https://india-faker.vercel.app/) · [MIT license](./LICENSE)

## Quick start

Requires Node.js 14 or later.

~~~bash
npm install india-faker
~~~

~~~js
const { person, generate, setSeed, clearSeed } = require("india-faker");

const profile = person({ region: "west" });

setSeed(42);
const students = generate("student", 5, { region: "south" });
clearSeed();

console.log(profile, students);
~~~

Reset the same seed before the same sequence of calls to reproduce its output. Each generator call advances the seeded sequence.

## API reference

| API | Returns |
| --- | --- |
| `person({ region, gender }?)` | Name, gender, phone, email, and region |
| `student({ region, gender }?)` | Name, gender, roll number, course, branch, college, year, percentage, and CGPA |
| `phone()`, `email(name?)` | An Indian-format mobile number or a sample email address |
| `address({ region, state }?)` | Street address, city, state, and sample PIN code |
| `city()`, `stateName()`, `cityState(options?)`, `pincode(state?)` | Location values or a city/state pair |
| `order()`, `product()` | Sample order or catalog data |
| `bank()`, `ifsc(bankName?)` | A mock bank record with a masked account number or a sample IFSC |
| `upi(name?)`, `aadhaar()`, `pan()` | Synthetic values in the corresponding formats |
| `generate(type, count, options?)` | An array of generated values |
| `setSeed(number)`, `clearSeed()` | Controls whether subsequent calls use seeded randomness |

Supported regions are `north`, `south`, `west`, and `east`. The profile generators accept `male` and `female` as gender options.

Bulk generation supports `person`, `phone`, `email`, `address`, `city`, `state`, `pincode`, `student`, `order`, `product`, `bank`, `ifsc`, `aadhaar`, `pan`, and `upi`. Pass an options object for `person`, `student`, or `address`. Use the individual generators for string arguments such as a name or bank.

Generated values are fixtures for development and testing. Treat them as unverified and keep them out of live messaging, payment, and identity workflows.

## Development

~~~bash
git clone https://github.com/TanayHingane/india-faker.git
cd india-faker
npm test
~~~

For bug reports or suggestions, open a [GitHub issue](https://github.com/TanayHingane/india-faker/issues).
