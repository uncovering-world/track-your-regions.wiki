#### Introduction

Welcome to the wiki for
the [Track Your Regions](https://github.com/OhmSpectator/track-your-regions)
project! This platform aims to provide a web service that helps users keep track
of regions they have visited and experiences they have had. For more details,
you can read
the [main README](https://github.com/OhmSpectator/track-your-regions/blob/main/README.md).

---

#### Document Drafts

We are continuously working on improving the project and its documentation. You
can find various document drafts related to the project in the following shared
Google Drive directory:

- [Document Drafts Directory](https://drive.google.com/drive/folders/1p2d_bNlSf2673oRMfOK66HgLGm9J5g4V)

---

#### Domain Model

This project is based on the principles of Domain-Driven Design (DDD). DDD is a
software development methodology that aims to align the software model with the
business domain. You can read more about DDD on the following page:
[[DDD Overview]].

The domain model is a key component of the project. It defines the entities and
relationships that make up the core of the application. You can read more about
the domain model on the following page: [[Domain Model]].

---

#### User Stories

Understanding the user's perspective is crucial for the success of this project.
We have compiled a list of user stories to better understand the needs and
expectations of our users. You can read them on the following page:

- [[User Stories: General]]
- [[User Stories: Regions-Listing]]
- [[User Stories: Journey-Planning]]
- [[User Stories: Engagement-Level]]
- [[User Stories: Common-Experiences]]
- [[User Stories: Educational-Features]]
- [[User Stories: AI-Driven-Interview]]

---

#### Additional Resources

- [Backend README](https://github.com/OhmSpectator/track-your-regions/blob/main/backend/README.md)
- [Frontend README](https://github.com/OhmSpectator/track-your-regions/blob/main/frontend/README.md)
- [API Documentation](https://github.com/OhmSpectator/track-your-regions/blob/main/api/README.md)
- [Deployment README](https://github.com/OhmSpectator/track-your-regions/blob/main/deployment/README.md)

---

#### Regions Data Source

The list of regions available in the "Track Your Regions" project is primarily based on
data from [GADM](https://gadm.org/about.html). GADM stands for "Global Administrative
Areas," and it's a curated, academic project aimed at providing comprehensive geospatial
data. However, we have encountered several issues with GADM, including:

1. **Data Errors**: Some regions have inaccuracies 
   ([issue #20](https://github.com/OhmSpectator/track-your-regions/issues/20), 
   [issue #28](https://github.com/OhmSpectator/track-your-regions/issues/28)).
2. **Grouping Ambiguity**: The grouping of regions is sometimes unclear 
   ([issue #63](https://github.com/OhmSpectator/track-your-regions/issues/63)).
3. **Overly Formal Data**: Includes overly formal data, such as postal regions in Spain.
4. **Outdated Information**: The data was expected to be updated in Fall 2023, but as of 
   Summer 2024, it has not been updated.

Given these issues, we are considering alternatives such as:

* ESRI Administrative Boundaries ([issue #219](https://github.com/OhmSpectator/track-your-regions/issues/219))
* Cosmogony for OSM ([issue #206](https://github.com/OhmSpectator/track-your-regions/issues/206))


A page about mapping the GADM data to our model: [GADM Mapping](GADM-Mapping)

---

#### Web UI drafts

We are on the process of designing the web UI for the project. You can find
drafts of the UI in the following wiki pages:

- [[UI: Regions Listing, Draft]]

---

Feel free to explore and contribute!