<div align=center>

## Sprint 11

> Scrum Master: Greg Seal
`09.10.2023` - `22.10.2023`

</div>

### Planed Tasks

- [ ] Secure routes for `API`
- [x] Add image generation module
- [x] Continue trying to implement LLama as the article rewriter
- [x] Add article ranking record
- [ ] Client calls `article.list/` (404)
- [x] Fix `/article.summary` route
- [ ] ~~Fix scheduling on deployment~~
- [ ] Research ***Github Actions*** 
- [ ] Start doing ***Github Actions*** 
- [ ] Complete the rest of the tests

### Known Obstacles

- Excessive requirements to run llama for bulk rewriting of text
- Image generation requires a lot of powerful hardware, could be a factor in its implementation

### Definition of Done
- Make sure every part of the app works consistently
- Polish up everything what you have been working on

### Sprint Review and Retrospective

> Planned for 23.10.2023

</div>

<div align=center>

## Sprint 10

> Scrum Master: Artem Kechemaev

`17.08.2023` - `31.08.2023`

</div>

### Planed Tasks

- [x] Scraper having problems scraping sentences with clickable links
- [ ] Secure routes for `API`
- [ ] Client calls `article.list/` (404)
- [x] Improve backup flow
- [ ] Fix `/article.summary` route
- [ ] ~~Fix scheduling on deployment~~
- [x] Research cross embedding
- [x] Fix text structure in re-writer module
- [ ] Research ***Github Actions*** 
- [ ] Start doing ***Github Actions*** 
- [ ] Complete the rest of the tests

### Known Obstacles

- Getting VM for paraphraser

### Definition of Done
- Make sure every part of the app works consistently
- Polish up everything what you have been working on

### Sprint Review and Retrospective

> Planned for 04.09.2023

</div>

<div align=center>

## Sprint 09

> Scrum Master: Aardhyn Lavender

`31.07.2023` - `10.08.2023`

</div>

### Planed Tasks

- [x] Scrape and Paraphrase daily.
- [x] Category issues
- [x] Store article embeddings in the database.
- [x] Research and refine paraphraser module.
- [x] Research image generation models.
- [x] Testing framework preparations.

### Known Obstacles

- Onboarding a new team member

### Definition of Done
- Make sure every part of the app works consistently
- Polish up everything what you have been working on

### Sprint Review and Retrospective

> Planned for 14.07.2023

</div>

<div align=center>

## Sprint 08

> Scrum Master: Greg Seal

`17.07.2023` - `31.07.2023`

</div>

### Planed Tasks

- [x] Simplify project setup (.env files etc).
- [x] Update front end categories to match existing database categories.
- [x] Update postman documentation.
- [x] During scraping, Check if articles already exist before saving to database. 

### Known Obstacles
- Becoming fully accustomed with how the categories are now incorporated into the front end


### Definition of Done
- Make sure every part of the app works consistently
- Polish up everything what you have been working on



### Sprint Review and Retrospective

> Planned for 31.07.2023



<div align=center>

## Sprint 07

> Scrum Master: Greg Seal

`12.06.2023` - `12.06.2023`

</div>

### Planed Tasks

- [ ] Deploy and execute re-writer Module
- [ ] Fix category issues
- [ ] Plan presentation of application

### Known Obstacles

- Deployment might take time
- Still real busy with other assignments at the moment due to the end of Semester
- Some issues will arise as we go, so we make this sprint plan simple for now

### Definition of Done

- Make sure every part of the app works consistently
- Polish up everything what you have been working on

### Sprint Review and Retrospective

> Planned for -------

</div>

<div align=center>

## Sprint 06

> Scrum Master: Artem Kechemaev

`29.05.2023` - `12.06.2023`

</div>

### Planed Tasks

- [x] Test Compose build on server ( #57 )
- [ ] Create rewriter module ( #56 )
- [x] Live Deployment ( #20 )
- [x] Add article re-writer into scraping process ( #51 )
- [x] Implement Categories in API ( #59 )
- [x] Change field type ( #61 )
- [ ] client calls `article.list/` ( 404 ) ( #38 )

### Known Obstacles

- Deployment might take time
- Still real busy with other assignments at the moment due to the end of Semester
- Categories has been a bit of a rabbit hole
- Some issues will arise as we go, so we make this sprint plan simple for now

### Definition of Done

- Make sure every part of the app works consistently
- Polish up everything what you have been working on

### Sprint Review and Retrospective

> Planned for `Monday 12th of June 2023`

</div>

<div align=center>

## Sprint 05

> Scrum Master: Aardhyn Lavender

`08.05.2023` - `25.05.2023`

</div>

### Planed Tasks

- [x] Implement [Semantic Search API](https://documenter.getpostman.com/view/18456662/2s93CUGVNW#4ffda3e1-16d7-4019-8af4-3274898806dc) in client.
- [x] Real categories from scraper - Discuss the categories we want to limit.
- [ ] ~~Organize deployment.~~ 
- [x] *Deployment preparations.*
- [ ] ~~Quality assurance.~~
- [x] Server housekeeping (`/server/route/article.ts` is getting a little large)
- [x] Rewriting research and prototype (possible basic implementation)

### Known Obstacles

- ~~Deployment might take time~~
- Deployment will not be possible this sprint
- We're real busy with other assignments at the moment
- Categories has been a bit of a rabbit hole

### Definition of Done

- All additions to the front-end must be responsive and accessible.

### Sprint Review and Retrospective

> ~~Planned for `Thursday 18th 2023`~~ <br/>
> ~~Planned for `Monday 22th 2023`~~ <br/>
> ~~Postponed to `Thursday 25th 2023`~~<br/>
> Planned for `Monday 29th 2023` (<sup><sub><sub>last time we promise...</sub></sub></sup>)

<div align=center>

## Sprint 04
`24.04.2023` - `08.05.2023`

</div>

### Planned Tasks

- [x] Finish spiders for Fox and New York Times news
- [ ] Categories for articles
- [x] Semantic Search research and route
- [x] Responsiveness
- [x] Rewording model research

<div align=center>

## Sprint 03
`27.03.2023` - `09.04.2023`

</div>

### Planned Tasks

- [x] `article.list` *Sorting* and *Filtration*
- [x] article category mocking
- [X] Site footer
- [X] Multiple News Sources
- [X] Database backup ( and restoration ) solution.

<h2 align=center>Sprint 02</h2>
<div align=center><code>13.03.2023</code> - <code>26.03.2023</code></div>

### Planned Tasks

- [x] `article.summary` ~~&& `article.delete` routes~~ route complete
- [x] Organize production deployment with Rob.
- [ ] Finish spiders for **_CNN_** and **_FOX NEWS_**
- [X] Make the function to delete/clear the file after sending data to db (Scrapy)

<div align=center>

## Sprint 01

`27.02.2023` - `12.03.2023`

</div>

### Planned Tasks

- [x] Research and Development: Database and back-end ( framework and language ) 
- [x] Research and Development: Front-end application ( `React` and `Vite`, `JavaScript` ( `Typescript`? ) )
- [x] Research and Development: Web scraper ( `Scrapy` ) [link](https://scrapy.org/)
- [x] Research and Development: Machine learning ( `Hugging Face` ) [link](https://huggingface.co/)
- [x] Initial Layout design: Begin designing and implementing a front end desktop layout