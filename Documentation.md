# Getting Started

Install `vue3-form-validation` with your favorite package manager:

```bash
yarn add vue3-form-validation
# or with npm
npm install vue3-form-validation
```

Configure the validation through `createValidation` and pass it to the app:

```ts
import { createValidation } from 'vue3-form-validation'

const validation = createValidation({
  defaultValidationBehavior: 'lazier',
  validationBehavior: {}
})

app.use(validation)
```

Start using `useValidation` throughout the application.
