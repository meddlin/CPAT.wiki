## Blending React, Formik, yup, a UI library, and Meteor.js

### Reference Docs

Feel free to reference this as much as needed. All of the answers are *technically* found in these resources. Providing the links above the content so it's immediately obvious how much is standing on the shoulders of giants. A properly placed third-party article won't go unappreciated ;)

- React -- [https://reactjs.org/docs/getting-started.html](https://reactjs.org/docs/getting-started.html)
- Formik -- [https://jaredpalmer.com/formik/docs/overview](https://jaredpalmer.com/formik/docs/overview)
- yup -- [https://github.com/jquense/yup](https://github.com/jquense/yup)
- MS Office Fabric UI -- [https://developer.microsoft.com/en-us/fabric#/](https://developer.microsoft.com/en-us/fabric#/)
- Meteor React tutorial -- [https://www.meteor.com/tutorials/react/creating-an-app](https://www.meteor.com/tutorials/react/creating-an-app)

### Other specifics

- `withFormik` -- [https://jaredpalmer.com/formik/docs/api/withformik](https://jaredpalmer.com/formik/docs/api/withformik)
- `withTracker` -- [https://guide.meteor.com/react.html#using-withTracker](https://guide.meteor.com/react.html#using-withTracker)

Putting it all together, this solution combines wrapper components and higher-order components as major pieces of the design. Be sure to have a passing understanding of those before continuing.

## Writing a simple "create company" form

### Review the schema

We will be walking through *one* solution for writing a form to create a `Company` document in the database. The data structure is simplistic for brevity.

```js
// Using `simpl-schema` to define this document schema for MongoDB

Company = {
  name: {
    type: String
  },
  relations: {
    type: String
  }
}
```

> For easier Meteor/MongoDB habits, here's the package referenced above. \
> `npm install simpl-schema --save` [https://www.npmjs.com/package/simpl-schema](https://www.npmjs.com/package/simpl-schema)

### Wrapper-component design

We'll have two components

- [ ] One "form" component to directly handle handle form concerns (formik, yup, some UI)
- [ ] A wrapper to supply Meteor data and provide styling needs outside of the the UI library

The "form" component starts off pretty simple. Create a new file, `CompanyCreateForm.js`, and place the following code snippet inside it.

```js
import React, { Component } from 'react';
import { withFormik, Form } from 'formik';
import * as Yup from 'yup';
import { TextField, PrimaryButton } from 'office-ui-fabric-react';

class CompanyCreateForm extends Component {
  render() {
    // Render function will go here later.
  }
};

// Don't worry about the seemingly verbose export. This will quickly change.
export default CompanyCreateForm;
```

So, we have our imports setup, and this is the basic boilerplate for a traditional "class-style" component. *Good.* Next, we'll start building out our form.

### Wrapper-component design: Form Elements

Replace the `render()` function with the following; *I've included the class definition for easy copy/paste points.*

```js
class CompanyCreateForm extends Component {
	render() {
		const { 
			values,
			touched,
			errors,
			dirty,
			handleChange,
			handleBlur,
			handleSubmit,
			handleReset,
			isSubmitting
		} = this.props;

		return (
			<Form>
				<h3>Create a company</h3>

				<TextField
					name="name"
					label="Name"
					type="text"
					onChange={handleChange}
					onBlur={handleBlur}
					value={values.name} />
				{(touched.name && errors.name) ? <div>{errors.name}</div> : ""}

				<TextField
					name="relations"
					label="Relations"
					onChange={handleChange}
					onBlur={handleBlur}
					value={values.relations}
					margin="normal" />
				{(touched.relations && errors.relations) ? <div>{errors.relations}</div> : ""}

				<PrimaryButton
					type="submit"
					text="Submit" />

			</Form>
		);
	}
};
```

Alright. That's quite a bit, but it's simple. 

We've pulled in `<Form>` from `formik`, but notice we don't have to do anything special for the base `<form>` HTML tag this abstracts away from. We simply declare it, and `formik` knows we're creating a form.

Notice `<TextField>` and `<PrimaryButton>` are coming directly from Fabric UI. This might seem confusing (because `formik` supplies its own *very similar* components for the same job!), but the short answer is this: These components are abstracting `<input>` and `<button>` HTML tags--*the same tags `formik` is expecting ***and*** handling behind the scenes here*--only the Fabric UI components are automatically supplying some styling. So, use the Fabric UI components *wherever* you see fit!

### Wrapper-component design: Formik HOC Setup

Let's tie in the formik controls using `withFormik()`.

```js
const formikEnhancer = withFormik({
	mapPropsToValues({ name, relations }) {
		return {
			name: name || '',
			relations: relations || ''
		}
	},
	validationSchema: Yup.object().shape({
		name: Yup.string().required("Name is required.")
	}),
	handleSubmit: (values, { props, setSubmitting }) => {
		const { name, relations } = values;
		const { insertDocFunc } = props.meteorSubd;

		if (name) {
			// kick-off server-side methods to store in DB, here
			console.log(`Submit on Company Create form. Name: ${name}`);
			insertDocFunc({ name });
		}

		setSubmitting(false);
	}
})(CompanyCreateForm);

export { formikEnhancer as CompanyCreateForm};
```

At this point, the whole form component should look like this.

```js
class CompanyCreateForm extends Component {
	render() {
		const { 
			values,
			touched,
			errors,
			dirty,
			handleChange,
			handleBlur,
			handleSubmit,
			handleReset,
			isSubmitting
		} = this.props;

		return (
			<Form>
				<h3>Create a company</h3>

				<TextField
					name="name"
					label="Name"
					type="text"
					onChange={handleChange}
					onBlur={handleBlur}
					value={values.name} />
				{(touched.name && errors.name) ? <div>{errors.name}</div> : ""}

				<TextField
					name="relations"
					label="Relations"
					onChange={handleChange}
					onBlur={handleBlur}
					value={values.relations}
					margin="normal" />
				{(touched.relations && errors.relations) ? <div>{errors.relations}</div> : ""}

				<PrimaryButton
					type="submit"
					text="Submit" />

			</Form>
		);
	}
};

const formikEnhancer = withFormik({
	mapPropsToValues({ name, relations }) {
		return {
			name: name || '',
			relations: relations || ''
		}
	},
	validationSchema: Yup.object().shape({
		name: Yup.string().required("Name is required.")
	}),
	handleSubmit: (values, { props, setSubmitting }) => {
		const { name, relations } = values;
		const { insertDocFunc } = props.meteorSubd;

		if (name) {
			// kick-off server-side methods to store in DB, here
			console.log(`Submit on Company Create form. Name: ${name}`);
			insertDocFunc({ name });
		}

		setSubmitting(false);
	}
})(CompanyCreateForm);

export { formikEnhancer as CompanyCreateForm};
```

- [x] One "form" component to directly handle handle form concerns (formik, yup, some UI)