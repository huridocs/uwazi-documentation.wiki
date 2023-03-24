[Google Season of Docs](https://developers.google.com/season-of-docs) provides support for open source projects to improve their documentation and gives professional technical writers an opportunity to gain experience in open source.

HURIDOCS is participating Google Season of Docs 2023 with "Enhance Uwazi Documentation" project. 
Please see below for detailed information about our project. 

# Enhance Uwazi Documentation
## About Uwazi
Uwazi (current version 1.109.2, first release in December 2017) is a MIT-licensed open source database application that allows users to capture, organize and make sense of a set of facts, observations, testimonies, research, documents and more. It is primarily built by software engineers of international nonprofit, HURIDOCS – Human Rights Information and Documentation Systems. Our user base are human rights organizations, and we develop tools and strategies to accommodate the informational and documentation needs of human rights defenders around the globe.

Our code is available on Github (https://github.com/huridocs/uwazi), and we enthusiastically welcome contributors from around the world. Learn more at https://uwazi.io/. 

## About this project
Our tool consists of two different packages: the Uwazi API, a powerful set of endpoints to interact directly with a user’s collection; and the Uwazi CLIENT web application, which provides a GUI to interact with the API, create and interact with the data.

Our current documentation of the Uwazi Client has mostly been written by the developers in a very technical language. It was mostly aimed to serve as an internal documentation for further development. We now understand that this part of the documentation needs to be addressed to the admin users of collections in order to configure and expand their data possibilities. We have spent a significant amount of time writing this documentation for end users, unifying terms and isolating paths of common procedures within the tool, but it still requires a more thorough structural review from experts in app documentation.

On the other hand, the API documentation has never been properly developed, as most interaction with the API is currently done by the developers themselves, and reverse-engineering the endpoints is, more or less, the common practice.

As our tool has become more impactful and new partners have shown interest in creating additional clients for our API, it has become painfully obvious that we require proper API documentation, both for external use, and for faster development within our own processes.

We have started looking into automated ways of extracting properties and types from our Route definitions, but current solutions would require a complete rewrite of the endpoints so we are looking for expert advice on the best approach at achieving sustainable results, be them by manually updating the documentation or by automating it.

## Project scope
The Uwazi project will include:

* Refining the Client documentation to be more comprehensive of all the available features and customization options.
* Improving the language and documentation approach in order to require less technical knowledge and less notion of how the system works internally, as opposed to how the end or admin user should interact with it.
* Beginning to document the API and prioritize which endpoints are more likely to be used by external client contributors.
* Researching the possibility of creating an automated API documentation without the need to rewrite the entire codebase.

What is out of the scope of this project:

* Customization of the Uwazi platform requires some technical knowledge of HTML, CSS and, depending on the complexity of the data presented by the pages, even minor Javascript knowledge. It is beyond the scope of this project to teach non-technical users how to develop proper web pages, but rather how to use the platform’s abstractions to render the intended results.
* It is beyond the scope of this project, at least for the foreseeable future, to rewrite our entire backend API in order to accommodate the needs of automated API documentation tools.

We have two separate teams that contribute to the documentation – the programs team which is responsible for the language and making the documentation accessible to non-technical users, and the developers who help with the technical aspects of the documentation. The programs team is already structured with one person responsible for writing and coordinating the documentation process. The development team has a dedicated backend team for normal development, however it is still unclear how to structure the API documentation process.

We are looking for one strong technical writer that can work at a 60-70% time commitment. The Client-side documentation should take about 3+ months to complete. The API documentation is still unclear as the documentation process is not yet fully defined.

## Project evaluation
Currently our programs team and our web pages developer handle the vast majority of the users needs in terms of personalization of the data models, the customization of pages and data visualization. From the 300+ collections we host, very few have opted to create their own designs and programming of pages due to the lack of proper documentation.

We aim to start small focus groups that already have tech-savvy personnel within their organizations to have a first round of feedback on the new documentation and how it translates into their ability to create personalized content.

After a first round of one-on-one feedback, we will intervene less in the customization process for new and existing users and monitor how many collections are designing custom pages by themselves without recurring to our programs team.

As for the API documentation, we have a key partner that already relies on our regular feedback as to how to interact with our endpoints, a good measure of the level of the API documentation would be a considerably reduced feedback loop with this key partner as they develop the new mobile-based Client for the Uwazi API.

## Project timeline
We expect the technical writer to work on this project for 6 months.

|**Dates**|**Action Items**|
|:---------|:-----------------|
|May       |Onboarding and audit of existing documentation|
|June - August|Update and improve Client documentation|
|September - October|Begin API documentation and assess the possibility of automation|
|November|Project completion|

## Project budget
||**Amount (USD)**|**Running Total**|**Justification**|
|:-|:---------------|:----------------|:----------------|
|Technical writer|10,500|10,5000|Salary (70%) over a 6-month period|
|Design & Video documentation|4,500|15,000|Design or screencast support of the guide|
|TOTAL|15,000|15,000| |

## Contact us
If you wish to apply for this position, please send your CV and a cover letter to jobs@huridocs.org by 14 April 2023. 
Subject: Technical Writer. If you have any specific questions, please reach out to HURIDOCS’ Tech Lead, Rafa Pólit, at rafa@huridocs.org.




