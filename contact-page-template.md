# Contact Page Template

Use this template to plan or recreate the contact section from the portfolio HTML page.

## Page metadata

- **Page title:** `[Your site name] | Contact`
- **Page description:** `[Short description of how visitors can contact you]`
- **Author:** `[Your name]`
- **Intro:** `Have a project, a question, or just want to say hello? Send me a note—I’d be glad to hear from you.`

## Navigation

- [Home](/)
- [Work](/work)
- [About](/about)
- **Contact**
- [Tutorials](/tutorials)
- [GitHub]([GitHub URL])
- [Instagram]([Instagram URL])
- [LinkedIn]([LinkedIn URL])
- [Pinterest]([Pinterest URL])

## Contact section

### Heading

## Let’s make something meaningful.

**Kicker:** `Have a good one in mind?`

`Have a project, a question, or just want to say hello? Send me a note—I’d be glad to hear from you.`

### Contact form

**Form endpoint:** `[Form submission URL]`

**Method:** `POST`

#### Fields

1. **First name**
   - Input type: `text`
   - Field name: `firstname`
   - Autocomplete: `given-name`
   - Required: Yes

2. **Last name**
   - Input type: `text`
   - Field name: `lastname`
   - Autocomplete: `family-name`
   - Required: Yes

3. **Email**
   - Input type: `email`
   - Field name: `email`
   - Autocomplete: `email`
   - Required: Yes

4. **Message**
   - Input type: `textarea`
   - Field name: `message`
   - Rows: `5`
   - Required: Yes

#### Actions

- **Send message** — submits the form.
- **Reset** — clears all fields.

## Footer

- [Home](/)
- [Work](/work)
- [About](/about)
- **Contact**
- [Tutorials](/tutorials)
- [GitHub]([GitHub URL])
- [Instagram]([Instagram URL])
- [LinkedIn]([LinkedIn URL])
- [Pinterest]([Pinterest URL])

`[Your site name] © [Start year]-[Current year] All Rights Reserved`

## Implementation notes

- Keep labels connected to inputs with matching `for` and `id` values.
- Use native browser validation for required fields and email formatting.
- Preserve keyboard accessibility and visible focus states.
- Provide a success and error message after submission.
- Replace all bracketed placeholders before publishing.
