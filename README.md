<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Ren Stanforth: software engineer and WordPress expert, backend and DevOps, from Cebu, Philippines. Building 30 apps in 30 days." src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://renstanforth.com/"><img alt="Website" src="https://img.shields.io/badge/renstanforth.com-047857?style=for-the-badge&logo=wordpress&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/renstanforth/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://x.com/TheMrsStanforth"><img alt="X" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://www.youtube.com/channel/UCZZgiEkVX4UeOJsNsezc6iA"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <a href="https://stackoverflow.com/users/2548908/ren-camp"><img alt="Stack Overflow" src="https://img.shields.io/badge/Stack_Overflow-FE7A16?style=for-the-badge&logo=stackoverflow&logoColor=white"></a>
  <a href="mailto:mail@renstanforth.com"><img alt="Email" src="https://img.shields.io/badge/Email-C14438?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

## <img src="https://emojis.slackmojis.com/emojis/images/1531849430/4246/blob-sunglasses.gif?1531849430" width="28"/> Hey there, I'm Ren!

I'm a software engineer and WordPress expert from Cebu, Philippines <img src="https://cdn-icons-png.flaticon.com/512/203/203027.png" width="16"/>, and WordPress deputy manager at **createIT**, a software company based in Poland. I build themes and plugins, and I like the parts around them just as much: backend, servers, Docker and deploy pipelines.

- 🧑‍💻 Leading WordPress work and mentoring the team at createIT
- 🛠️ Themes, plugins, REST APIs, performance and security
- 🐳 Local-to-production parity: Docker, Nginx, CI/CD, DigitalOcean, Cloudflare
- 🌱 Right now: shipping **30 apps in 30 days** (below)
- 💬 Ask me about WordPress architecture, performance and deployments

## 🚧 30 Apps in 30 Days

<p align="center">
  <a href="https://renstanforth.com/30-apps-30-days/"><img alt="Apps shipped" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frenstanforth.com%2Fwp-json%2Fapp-challenge%2Fv1%2Fshowcase&query=%24.done&suffix=%20shipped&label=30%20apps%20in%2030%20days&color=047857&style=for-the-badge&cacheSeconds=3600"></a>
  <a href="https://renstanforth.com/30-apps-30-days/"><img alt="Follow along" src="https://img.shields.io/badge/follow_along-showcase_%E2%86%92-1c1917?style=for-the-badge"></a>
</p>

Since December 1, 2026, I ship one small app a day, drawn at random from a deck of ideas. Each one is built, tested and deployed for real, with its own repo and an automated release pipeline.

| Day | App | Built with |
|:---:|-----|------------|
| 01 | **[App Challenge Randomizer](https://renstanforth.com/30-apps-30-days/)**: shuffles the deck in WP Admin, creates each day's repo and powers the showcase | WordPress plugin · PHP · GitHub API |
| 02 | **[Quote of the Day](https://renstanforth.com/)**: the green bubble on my site, with one-click sharing | WordPress plugin · PHP · Popover API |
| 03 | **[Did I Drink Coffee Today?](https://coffee.renstanforth.com/)**: one tap to log a cup, push reminders, passkey sign-in | Cloudflare Workers · D1 · PWA · Web Push |
| 04 | **[Up for Sale](https://sale.renstanforth.com/)**: my things for sale with live statuses, reserve requests and countdowns | SvelteKit · Cloudflare Workers · D1 · Workers KV |
| 05 | **[Cebu Beatboxers](https://cebubeatboxers.renstanforth.com/)**: collectible cards for my city's beatbox scene, with verified titles, crews and events | SvelteKit · Cloudflare Workers · D1 · Passkeys · Google sign-in |
| 06 | **[Beatbox Tournament](https://cebubeatboxers.renstanforth.com/battles)**: brackets, phone scoring for judges and live results for our battles, with titles landing on the winners' cards | SvelteKit · Cloudflare Workers · D1 · Durable Objects · WebSockets |

<p align="center">
  <sub>Live from Day 3:</sub><br>
  <a href="https://coffee.renstanforth.com/"><img alt="Coffee average" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcoffee.renstanforth.com%2Fapi%2Fpublic%2Fren&query=%24.average_per_day&suffix=%20cups%2Fday&label=%E2%98%95%20coffee%20average&color=047857&style=flat-square&cacheSeconds=3600"></a>
  <a href="https://coffee.renstanforth.com/"><img alt="Coffee streak" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcoffee.renstanforth.com%2Fapi%2Fpublic%2Fren&query=%24.streak&suffix=%20days&label=streak&color=4a2c1d&style=flat-square&cacheSeconds=3600"></a>
  <a href="https://coffee.renstanforth.com/"><img alt="Cups logged" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcoffee.renstanforth.com%2Fapi%2Fpublic%2Fren&query=%24.total&suffix=%20cups&label=logged&color=c08552&style=flat-square&cacheSeconds=3600"></a>
</p>

## 🧰 Open source

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🐳 <a href="https://github.com/renstanforth/wp-docker-starter">wp-docker-starter</a></h3>
      A production-parity WordPress dev environment: nginx, PHP 8.3-FPM and MariaDB, configured to match a real server.
      <br><br><img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
    </td>
    <td width="33%" valign="top">
      <h3>🛡️ <a href="https://github.com/renstanforth/email-proxy">email-proxy</a></h3>
      Hides email addresses from spam bots with single-use cryptographic tokens. No plugin, no JavaScript.
      <br><br><img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white">
    </td>
    <td width="33%" valign="top">
      <h3>🍅 <a href="https://github.com/renstanforth/oras-o-meter">oras-o-meter</a></h3>
      A Pomodoro browser extension I built to manage my own time.
      <br><br><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
    </td>
  </tr>
</table>

## 🛠️ Things I build with

<p align="center">
  <img alt="WordPress, PHP, JavaScript, TypeScript, Laravel, React, Vue, Svelte, Node.js, Tailwind CSS, Sass" src="https://skillicons.dev/icons?i=wordpress,php,js,ts,laravel,react,vue,svelte,nodejs,tailwind,sass&perline=11">
  <br><br>
  <img alt="Docker, Nginx, Linux, MySQL, PostgreSQL, GitHub Actions, Cloudflare, AWS, Firebase" src="https://skillicons.dev/icons?i=docker,nginx,linux,mysql,postgres,githubactions,cloudflare,aws,firebase&perline=9">
</p>

---

<p align="center">
  Thanks for stopping by! I'd love to <a href="https://www.linkedin.com/in/renstanforth/">connect</a>. ☕
</p>
