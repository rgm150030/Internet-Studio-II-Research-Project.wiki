# Wordpress Research Brief: Theme Customization

## by Ryan Matlack and Travis Harvey

### Introduction (Ryan Matlack)

This research was conducted by Ryan Matlack and Travis Harvey with the intent of examining the topic of theme development and customization within the website platform Wordpress. This research is comprised of the platform's background and history, followed by an explanation of how themes (and specifically child themes) can assist developers, followed by assorted insights from our research. Each section contains specific queries accompanied by the respective answers.

### History/Background (Ryan Matlack/Travis Harvey)

_Where did this topic originate? (Travis Harvey)_

On February 17, 2005 Matt Mullenweg announced that the 1.5 update of Wordpress would include a new theme system that would allow users to change themes with a single click or have different themes for different sections of their website. (https://wordpress.org/news/2005/02/strayhorn/)

With the 8497 Changeset on July 30, 2008, “theme inheritance” became a full, supported feature in Wordpress (though it was already an idea that people were doing before becoming a part of the main system). This was the seed that would become the child theme hierarchy today. (https://wordpress.org/news/2008/12/coltrane/)

Before this change, theme inheritance was different than today in that it would “allow you to do was use the templates of one theme (the parent theme) and the stylesheet of another (the child theme)”. After the update, this was changed to the system used nowadays where the user creates a “child theme” that inherits the styles and formats of the parent theme and allows the user to make changes without risking them being removed with a theme update. (http://archive.extralogical.net/2008/08/theme-inheritance/)

_Who are the thought leaders behind your topic? (Travis Harvey)_

Matt Mullenweg is the founder of Wordpress and the CEO of Automattic, which is the corporation that continues to develop Wordpress. Since he’s the main person behind a lot of Wordpress’ main development decisions, it’s only natural that he would have a strong hand in deciding the main focus of the child theme’s future. (http://ma.tt/ )

Ryan Boren is the Lead Developer of Automattic and has been a developer for Wordpress since at least 2005, judging by his blog. He has many posts dating back to that date that also involve Wordpress themes and how they could or should be utilized that can be extended into child themes. (http://ryan.boren.me and https://ryan.boren.me/?s=theme)

_What does the future hold for this topic? What are new developments? (Ryan Matlack)_

The new “Calypso” back-end user interface will make it easier than ever to navigate the child theme and enact the necessary changes to the site. Thanks to the enhanced REST API, a greater focus is being stressed for JavaScript coding within Wordpress. By de-emphasizing PHP while increasing emphasis on front-end languages, Wordpress will prove even more customizable. This de-emphasis, some Wordpress users estimate, will spark a new wave of site innovation and development, requiring Wordpress developers to increase their JavaScript knowledge. The Customizer is also increasing in its number of possible functions, resulting in a greater suite of theme development options. (https://premium.wpmudev.org/blog/future-of-wordpress-2016/)

Each and every new addition to the Wordpress platform in version 4.4.2 (the most current iteration) is detailed here: https://codex.wordpress.org/Version_4.4.2. Wordpress continues to increase focus on making the Customizer easily accessible and simple to use.

### Theme/Child Theme Uses (Ryan Matlack)

_How will this tool help developers and designers in their craft or process? (Ryan Matlack)_

One of the primary ways child themes will help developers is the ability to modify the source files without those changes being wiped out when new theme (or Wordpress) updates occur. Due to how the simple Wordpress updates work, new files are copied over old ones. All changes are also easier track. All the changes made exist in the child theme folder (in the hoster’s back end). If the theme is directly modified, the changes are scattered across a multitude of different file types and locations. If the code happens to get lost in a crash, child themes help by allowing for quick location and eradication of the corrupt code and eradicating. With these advantages, those interested in using Wordpress as a starting point for more advanced coding will make their website-creation easier, better organized, and above all, more secure against crashes. (http://themefuse.com/child-themes-what-they-are-how-to-use-them-and-why/)

### Research Insights and Further Resources (Ryan Matlack)

_Insights from your research (Ryan Matlack)_

Child themes behaved completely differently (and were even called something different) before they became a full part of Wordpress.

* Before this project, this research team was unaware of hooks and filters and their uses. These provide even more theme flexibility than originally assumed.

* Wordpress is evolving beyond its original intent. With each iteration of the platform, more and more flexibility is being introduced while adding additional learning curves. These evolutions are providing more opportunities for customization and development while also making fine control (in some respects) even harder.

* If a user desires the most control, self-hosting is the most advantageous method for accessing all the customization options Wordpress offers.

_Where can information be found about your topic and what kind of information is it (exercises, forums, code repos, etc.)? (Ryan Matlack)_

General Information:

* WP Codex - Theme development: https://codex.wordpress.org/Theme_Development
* WP Codex - How to create a child theme: http://codex.wordpress.org/Child_Themes
* WP Codex - Plugin API (mainly the hooks and filters sections): http://codex.wordpress.org/Plugin_API
* Another great overview of child themes and how customization works: https://www.smashingmagazine.com/2016/01/create-customize-wordpress-child-theme/
* More information on hooks and filters: https://www.tipsandtricks-hq.com/wordpress-action-hooks-and-filter-hooks-an-introduction-4163
* A catalogue of hooks: http://adambrown.info/p/wp_hooks

Lesson:

* Lynda.com lesson on working with child themes: https://www.lynda.com/WordPress-3-0-tutorials/WordPress-3-Building-Child-Themes/77859-2.html?bm=1
* Various theme tutorials: http://www.thedesignwork.com/wordpress-theme-development-tutorials/
* An overview presentation on Wordpress Theme Customization: https://prezi.com/-iikf2mo1kix/introduction-to-wordpress-child-themes-filters-actions-and-frameworks/ (Travis Harvey)

Forums:

* Wordpress official forums on themes and templates: https://wordpress.org/support/forum/themes-and-templates

Code:

* A quick search on GitHub yields numerous coding options: https://github.com/search?l=php&q=Wordpress+child+themes&ref=searchresults&type=Code&utf8=✓

### Conclusion (Ryan Matlack)

Wordpress is an incredible website platform that evolves constantly. The multitude of resources, coupled with the company's own efforts to make elements easier to customize, point toward a revolution in web development. This research team looks to the future of Wordpress theme development and customization with unbridled optimism and boundless excitement.