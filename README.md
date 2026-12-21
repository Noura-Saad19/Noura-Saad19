<h1 align="center">
  👋 Hi, I'm Noura Saad
</h1>

<h3 align="center">
  Laravel Full Stack Developer | PHP · MySQL · PostgreSQL | REST APIs & Multi-Role Dashboards
</h3>

<p align="center">
  I build the backend and the interface on top of it: dashboards, exam platforms and APIs that hold up once the data is real.
</p>

---

## 🙋‍♀️ About Me

I'm a dedicated Software Engineer with a strong focus on Laravel development. Most of my work is Laravel and PHP on the backend with React and Vue on the front end, and 3+ years of it has gone into systems where the same data has to look different to different people: three-role faculty dashboards, an exam platform with an admin side and a student side, and a logistics platform serving 80K+ users.

* Ship Laravel APIs with the test suite wired into CI, so a regression is caught before a release
* Build multi-role systems where each role gets its own path, not a hidden button
* Work the database layer: schema, relations and query performance on MySQL and PostgreSQL
* Handle the operational parts: queues and background jobs, uploads to S3, bilingual interfaces with RTL

---

## ⚙️ Core Expertise

* **Backend:** Laravel, PHP, REST APIs, queues and background jobs
* **Databases:** MySQL, PostgreSQL, Redis
* **Frontend:** React.js, Vue.js, JavaScript, Bootstrap, Blade
* **Real time:** Socket.IO
* **Quality:** PHPUnit, GitHub Actions, Postman
* **Storage:** Amazon S3

---

## 💼 Experience

**IVERA · Turbo** | Full Stack Engineer

An enterprise logistics platform with 80K+ users and millions of shipments. Among other things I worked on the S3 upload path, which went from about 60 seconds per upload to about 3.

**NajahNow** | Full Stack Engineer

A mental health platform: sessions that patients book and attend over an integrated Zoom call, plus a psychological assessment engine.

---

## 🧱 Systems I've Built

### Logistics & Supply Chain

* Shipment lifecycle, manifests and warehouse inventory in one platform
* The Missions module: parcel pickup, cash collection and returned parcels
* Transaction Requests, with an approval workflow behind them

### Booking & Sessions

* Referral and reservation flows on an Arabic-language mental health platform
* Zoom sessions integrated into the booking, so patients attend without leaving the site

### Education & Assessment

* Exam engine with a pass mark per exam and a result page per attempt
* Enrollment requests that the academy approves or declines
* Three role-scoped dashboards over one API

### Admin & Multi-Role Dashboards

* Role-scoped access enforced server-side, not hidden in the interface
* Per-role reporting visibility, so each role sees its own numbers
* Admin tooling that onboards a branch or a partner without a code change

### Reporting & Analytics

* Cross-tab reporting across any two dimensions, with the averages weighted correctly
* Early-warning views that name the reason behind each flagged student
* Ten operational reports in the logistics platform

---

## 🚀 Featured Work

### 🎓 [FPAUS: Faculty Performance Analysis Unit](https://project-demo.alwaysdata.net/fpaus)

**React · Laravel API · MySQL**

* Three role-scoped dashboards over one Laravel API: the quality office works on accreditation reports, the dean sees the college-wide picture, a doctor sees only their own courses and results
* 91,099 mark records imported and analysed
* 121 PHPUnit tests on the API and 27 frontend tests, both running on GitHub Actions

### 📚 [Learning Academy: Course Platform](https://project-demo.alwaysdata.net/learning-academy)

**Laravel · MySQL**

* Courses, trainers and categories in one Laravel app, with each course page carrying its trainer and its fee
* A student sends a request from the course page; the academy approves or declines it and the answer is emailed either way
* An approval enrolls the student on that course, so there is no second step after the email

### 📝 [Skills Hub: Online Skill Assessment](https://project-demo.alwaysdata.net/skills-hub)

**Laravel · Blade · Bootstrap · MySQL**

* Admin and student flows in one app: categories, exams, questions, and a pass mark per exam
* Students sit the exam and land on a result page with their score and whether they passed
* Bilingual Arabic/English, with the layout flipping to RTL

---

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,mysql,postgres,redis,react,vue,js,bootstrap,git,github,githubactions,postman&perline=7" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square&logo=phpunit&logoColor=white"/>
  <img src="https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white"/>
</p>

---

## 📊 GitHub Stats


<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Noura-Saad19&hide_title=false&hide_rank=false&show_icons=true&include_all_commits=true&disable_animations=false&theme=dracula&locale=en&hide_border=false&cache_seconds=14400" height="150" alt="stats graph"  />
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=Noura-Saad19&locale=en&hide_title=false&layout=compact&card_width=320&langs_count=5&theme=dracula&hide_border=false" height="150" alt="languages graph"  />
</div>


---

## 🔥 Streak Stats

<div align="center">

  <img src="https://streak-stats.demolab.com?user=Noura-Saad19&theme=dracula" alt="GitHub Streak" />

</div>

---

## 📈 Profile Views

<div align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=Noura-Saad19" />
</div>

---

## 🧠 Engineering Mindset

- **I choose the cost I can explain.** Caching a report makes the dashboard fast and the numbers a minute old, so I pick the trade-off the person reading it can live with, and I write down why while it is still fresh.
- **Performance is measured before it is claimed.** The upload path at Turbo went from about a minute to about three seconds because I timed where the file actually spent its time, not because I added a queue and hoped.
- **Security lives where the data is.** If a doctor may only see their own courses, that rule belongs in the query and the policy; hiding the button is not a boundary, because a request can be edited.
- **Maintenance is a design constraint, not a cleanup phase.** RTL was a layout decision made with the Arabic text on screen, tests run in CI instead of in a good mood, and three small pull requests beat one large one.

---

## 🤝 Connect With Me

<div align="center">
  <a href="mailto:noura.saad1901@gmail.com" target="_blank" rel="noopener noreferrer" aria-label="Gmail">
    <img
      src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&style=for-the-badge"
      height="35"
      alt="Gmail logo"
    />
  </a>

  <a href="https://www.linkedin.com/in/nourasaad19" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
    <img
      src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&style=for-the-badge"
      height="35"
      alt="LinkedIn logo"
    />
  </a>
</div>

---

<p align="center">
  ⭐ Don't forget to star repositories you find interesting!
</p>
