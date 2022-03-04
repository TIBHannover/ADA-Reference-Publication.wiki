# Resource locations for the job

* Output repo (fork if you want to edit): https://github.com/TIBHannover/ADA-Reference-Publication 
* Fidus files: https://write.handbuch.io/books/ 

book name - Benchmark Report 

Documents and book part labels: 

1. Book part: About the book

1 Copyright Page
				
2 Acknowledgements
				
3 Contributors	
			
4 Foreword	
			
2. Book part: Chapters

5 Text Section (Chapter 1)	
			
6 Text Section (Chapter 2)	
			
7 Text Section (Chapter 3)	
			
3. Book part: Back matter

8 Back Matter

* Issue reporting - https://github.com/TIBHannover/ADA-Reference-Publication/issues
* Project track - https://github.com/TIBHannover/ADA-Reference-Publication/projects/1
* Work Packages - https://github.com/TIBHannover/ADA-Reference-Publication/wiki/html-for-gitHub-pages-work-packages
* Documentation - https://github.com/TIBHannover/ADA-Reference-Publication/wiki

Note: Related documentation. There is other documentation related specifcally to getting 'internal' document features to work as outputs from Fidus Writer for processing by different outputs, including Vivliostyle. MVP list https://github.com/Health-Sprints/A-Machine/issues see label #MVP+α+Must

# Task areas

To get the configuration of the UHTML use in our setup to work as we would like a number of issues need addressing.

The working approach is to in rounds of improvement, firstly prioritising the bigger issues across the task area, and then additing additional rounds to fix smaller or earier problems, and to look for improvements, e.g., search is not essential to start with.

UHTML using Docsify - https://tibhannover.github.io/ADA-Reference-Publication/

Docsify - https://cs4rl.github.io/guide/

Project - https://github.com/TIBHannover/ADA-Reference-Publication/projects/1

## Navigation

This is the first priority.

This covers the left navigation and the 'on the page ToC' inline Contents.

## Internals

This covers content and styling issues for the web view only: reference styling, styling on the navigation, all parts of the content and styling of the book.

The first goal is that these are correct and not faulty.

## Externals

Linking to other formats and the repo.

# Tasks

## Navigation tasks

* 'on the page ToC' inline Contents
  * Fidus Book Part make the H1
  * The level down is made by class 'article title' - is our structure OK here in terms of being able to make a heirarchal set of headers into a ToC: H1, H2, H3, etc?
  * Top level sections can be change via the use of Fidus Parts of a Book sections and ordering articles in the Fidus book maker tool. Although this touches on the long standing problem that we eventually will need different section orders per output format.
    * There is an 'Internals' question here about whether we need these parts of a book to make section for structure, or / and if we want them to make H1s, which are also used inline?

* Left Navigation
  * Currently showing all levels. Instead we should have only two level show: The H1s from the Fidus Book parts and the CSS class - article title - which is the Fidus Document Title. Then anything below that is hidden with a arrow indicating collapsed subsections.
  * Note the section titles do highlight when the document is scrolled, this could mean sections open when they are arrived at in the Navigation. Hard to know as in the original Docsify there are separate html documents that are concatonated and pagination is used. We are not using pagination at present. Even if we did, it might mean we need to look at hour header hierarchy as there is a mixture of classes and lots og H1s.
  * There are numberling issues and indent issues - but these are not the priority issue.

## Internals tasks

* Front cover artwork - the first solution to this problem is not to have any on the web view. The front cover artwork can be in the other format and manually the creators can add it to the imprint page, or the like.
     
## Externals tasks

* To start with I have used an area in navigation about ToC to put in some place holders. This seems like a good site for linking to formats for now.
* Formats added are: PDF, print (meaning print-on-demand), ebook, Git, Webbook (short name for Vivliostyle Paged Web)
* It is not obvious how to create a set of static links to the content in the book repo, except for the PDF and Vivliostyle version. I will list the issues below. The objective is to have a setup where all the desired links are made automatically, either by being fixed addresses or in some other way. These links can have a default minimum set, like Git, eBook, Webbook. With others being able to be uncommented by the maintainer.
  * PDF - this can work in that the Template repo can contain a diretcory /pdf/ and the maintainer adds the manually generated PDF to the directory, naming the file book.pdf
  * Webbook Vivliostyle - this can work if we host Vivlioytle on the repo and make a locak link to the /uhtml/index.html file. Unsure if this is a good idea?
  * Print on demand - it would seem best that this is an optional link for the maintainer. A. To a page in the front matter, or an expernal link? A front matter page can allow the user to add a mlist of addresses and informtaion there B. Am external link can be to a repo page or other sales site. Even when selling on Amazon you want to list a variety of regional Amazon's.
  * eBook - problem here is that the file name changed depending on the book name
  * Git - dotn know how to have a realive link to a repo home for Github pages
* A template repo - the proposal is that there would be a template repo that users checkout and then output their book to from Fidus Writer. If the repo is checked out as a fork, then they can accept upstream updates.

# Implementation

## A GitHub Template

The idea is that a template repository exists that users fork and then output their Fidus content too.

* What should be in the template?
* How do you create a Github template, fork, and output?

# Route to implementing as a Template for other to use

1. Fork and output uhtml content from another book using Comphy elephant theme 4.3.22 SW
