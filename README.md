## 💜🌊 PurplWav Webpage  
The website for PurplWav, a family-run epilepsy awareness, outreach and research campaign in Durham Region, Ontario.

![The PurplWav home page](docs/home.jpg)

It's a static single-page app built with Vue 3, Vue Router, Vuetify, TypeScript and Vite. The project started from the AWS Amplify Vue template, and AWS Amplify still hosts it, but there's no backend.

## Features

- **Home**: Campaign introduction, with a link to donate to Aydin's Purple Army in support of Epilepsy Durham Region
- **About us**: Provides information about PurplWav's history and its team.
- **Epilepsy Facts**: Information and statistics regarding Epilepsy, including types, SUDEP information, and drug resistance.
- **Resources**: Local resources for those who live with epilepsy or live with a family member with epilepsy in Durham Region
- **First Aid**: What to do when someone has a seizure.
- **Contact us**: Links to our social media.
- **Aydin's Story**: The long journey our ambassador Aydin has endured as a child with epilepsy, with a timeline.

### Future Implementation
- **Newsletters**
- **Links to research and programs**

## Run it locally

You need Node.js 20 or newer.

```bash
npm ci
npm run dev
```

Vite prints the local address when the server starts. AWS Amplify builds the site with `npm run build`, as set in `amplify.yml`, and serves the `dist/` folder.

Each page is a component in `src/components/`, and the routes are in `src/router/index.ts`.

## License

This project is licensed under the MIT-0 License. See the LICENSE file.

## Contact

For any inquiries, please contact me at [dilara_leamen@icloud.com](mailto:dilara_leamen@icloud.com).
