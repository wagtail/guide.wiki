TLDR; most modern CMSes use autocomplete, and this would be my preference.

I like the way Strapi makes it clear which part of the editor guide each result comes from.

![image](https://user-images.githubusercontent.com/34743669/173597774-a3d1d68f-37d4-405e-b977-5a463a5f4f89.png)

Here is the main research...

# Competitor Analysis
As we have little time to research our users, one of the fastest ways of shortcutting this is by looking at what others do, who have the chance to do the research - copying best practice. Ideally the products that we look at should be as close as possible to our product, in use cases and users. I think this means looking at systems that provide written guidance for non-technical CMS editors.

Here is my thinking.

## Sites that have a search results page
Includes Drupal and Adobe Experience Manager.

The major benefit is the power that the results page gives you to filter by types or categories. One area where this might be useful would be to filter by Wagtail version - this depends on how we set search up. I would think we should set it to only search the version you are on, rather than all versions. Another benefit is that search results pages themselves can be linked to.

## Sites that have an autocomplete and no search results page
Includes Contentful, ContentStack, Wordpress, Umbraco, Prismic and Strapi

The major benefit is the speed and ease with which these can be used to find the relevant result. This works particularly well where the content you've typed in is highlighted in the search results themselves.

## Open questions
* Can we set up search to only search the current version / language of Wagtail?

We should also not forget that many people will use Google as the starting point.