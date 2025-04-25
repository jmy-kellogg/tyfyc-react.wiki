# TYFYC

# 🩻 Objective:

Tyfyc stands for “thank you for your consideration”. This app assist you with customizing a  resume and tracking your job applications. 

TYFYC does not track or store you data. Instead, it allows you to upload load and export resumes and your job hunt spreadsheet, and the information is only stored short-term locally in the browsers cookies.

The mission of this app is to automate the little task around applying and tracking during the job hunting process. We want to give you the best chance to get your foot through the door and set you up for success.   

# ✔️ Requirements:

## 👩🏻‍💻 Users:

**Frontend/Fullstack Software Engineers**

Ideally we would want this to work for anyone, but as this is a personal project I expect that I would be the only stakeholder/user. And to keep the initial scope of this small, the only expected user will have these qualities:

- Field: Software Engineer, Frontend, Fullstack
- Department: Engineering, Product
- Technology: Web Applications, SPA, JavaScript, Python
- Level: Mid - Senior
- Daily Use: 5-10 application submitted
- Search Status: Actively Looking

## 🎛️ Features:

**📑 Resume:**

- Manually add/change resume
- Exports formatted resume to a PDF
- Import existing resume pdf and it auto fills fields

**🗓️ Job Applications Tracker:**

- Import/Export job application history to csv
- Manually add/change Job Application
- Copy/Paste Job description and it auto fills fields

**🕹️ Suggestion:**

- Skills suggestion
    - scans job posting highlighting skills that you can 1 click add
- ATS score - Check resume against ATS and get recommendations for improvements
- Qualified Meter - get rating on how much your resume qualification matches job posting

## 📲 Tech Stack:

- Language: TypeScript
- Server:
    - Node.js
    - Express APi
- Frontend Framework: React.js
- Store
    - Redux
    - redux-persist to sync store to LocalStorage

# 🗺️ Roadmap:

## POC - resume exporter and importer (2-3 days)

![app-preview.png](attachment:dfa9f307-9943-4834-a0b8-a049ed72a236:app-preview.png)

We want to get the foundation going. We want to be able to input a resume manually, export a resume, import the resume, and store the info locally. These part are what we then build out the other features, and is the first requirements that we can full fill quickly.  

### **To Dos:**

- [x]  manual input resume data to a form
- [x]  saves locally (only to cookies)
- [x]  formats resume to a basic format
- [x]  exports to pdf

### **Out of Scope:**

- Input resume can be any format
    - We will only allow inputted resumes to be pdf produced by TYFC. This is because we will be manually parsing the pdf, so we can’t guarantee any other document will work.
- Inline changes
    - Having a separate form isn’t the best UX but it does get the job done
- Custom formatted Resume
    - The resume can only have one UI so that we can parse it consistently

## MVP - manually manage resume and job tracker (2 weeks)

![app-preview.png](attachment:60e4ec02-faee-4dc2-b86c-f4be30622d31:app-preview.png)

![small-preview.png](attachment:2fce685b-349f-41cd-82be-445955126228:small-preview.png)

This completing the main features of the Resume and Job Application Tracker. However, it’s excluding all of the “smart” features. Everything will be done inputing field via forms, or uploading from TYFYC created pdf/csv. 

So will actually helping the users save time? No, but it will be pretty. This will have all the essential part, and have the general format of the UI worked out. Having this version will help scope and focus on the Suggestion features. 

### **To Dos:**

- [x]  Show Job Application History list
- [x]  Export and import job application info
- [x]  Manually add and edit job application info
- [x]  Build out an intuitive UI

### **Out of Scope:**

- Import job posting via link
    - We’ve explored a bit. Scraping the page is easy enough, but the page format wildly varies, and copy pasting the job posting  solves a lot of the problems. It should be easy enough to add this feature back in, it’s just not worth the time right now to have a mostly broken feature.
- Auto filling from job posting
    - This is a bigger problem to tackle and would most likely create rabbit holes. As fun at this is, we have to get the manual form input working first.
- Any Suggestion Feature
    - Narrowing down how the app will work and use cases will help figure out the requirements of the the suggestion feature. Being to ambitious and broad right away might stagnate the project.

## Phase 1 - hardcoded querying suggestions

**Approach:** 

Begin implementing as much as the autofill and suggestion features for “best case” scenarios. We will keep up node and javaScript tools such as jQuery, regex, cheerio, and pdf2json. The UI should offer suggestions, but make it easy to manually correct.

**Why:**

The goal is deliver as much functionality as quickly as possible. Even with incomplete functionality, the plan is to work iteratively and continuously deliver. If we run into edge cases or unexpected challenges when adding a feature, we will push it to a later phase. This way we can test features as we go and gain better insight in real world use case before investing to much time in more complex solutions.

### **To Dos:**

- [x]  Auto-fill important fields from a copy paste job-posting
    - [x]  Company name
    - [x]  Job Title
- [x]  Highlight technical skills from job posting
- [x]  One click add skill from job post to resume

## Phase 2- wire up Chat GPT API for suggestions

**Approach:**

Add Chat GPT or another AI API to the application. Then apply to auto-fill and suggestion features. Then we can develop any remaining features.

**Why:**

The use cases of the app is simple enough that Ai could fulfill the request reliably. This would be an incredibly quick way to get everything working and open up a lot more possible features. The down side is that this solution costs more as it scales.  It also could conflict with the original mission of keeping personal data completely private. 

### **To Dos:**

- [x]  Setup  ChatGPT API to app
- [x]  Auto-fill all fields from copy/paste of job post
- [ ]  Auto-fill all fields from link of job post - Out of scope
- [ ]  Auto-fill all fields from imported of resume
- [ ]  Make suggested updates to resume

## Phase 3 - build custom NLP for suggestions

**Approach:**

Implement Python, and create a custom NLP/NLU solution. We will train a model against resume, and job postings. Then deprecate the chat GPT endpoints.

**Why:**

This approach is cheaper and more focused on our specific use case. Is fast and easy, but overkill for what our use case actually needs. Job posting and resumes don’t have that much variation. This should mean that this should be fairly reasonable to build. It just will be a bit more work, and is a new area to learn. 

### **To Dos:**

- [x]  Set up Python (Flask) backend
- [ ]  Introduce NLP package such as NLTK
- [ ]  Train a job posting model
- [ ]  Train a resume model
- [ ]  Create an NLP Api
- [ ]  Deprecate ChatGPT