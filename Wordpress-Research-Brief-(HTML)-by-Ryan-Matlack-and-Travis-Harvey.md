<!doctype html>

<head>
    <meta charset="utf-8">
    <meta name="author" content="Ryan Matlack and Travis Harvey">
    <meta name="description" content="Research Brief">
    <title> Wordpress Research Brief </title>
    <link rel="stylesheet" href="css/styles.css">
</head>

<body>
  <h1><u><em>Wordpress Research Brief: Theme Customization</em></u></h1>
  <h2><em>by Ryan Matlack and Travis Harvey</em></h2>
  <h3>Introduction (Ryan Matlack)</h3>
  <p>
    This research was conducted by Ryan Matlack and Travis Harvey with the intent of examining the topic of theme development and customization within the website platform Wordpress. This research is comprised of the platform's background and history, followed by an explanation of how themes (and specifically child themes) can assist developers, followed by assorted insights from our research. Each section contains specific queries accompanied by the respective answers.
  </p>

  <h3>History/Background (Ryan Matlack/Travis Harvey)</h3>
  
      <h4><em>Where did this topic originate? (Travis Harvey)</em></h4>
      <p>
        On February 17, 2005 Matt Mullenweg announced that the 1.5 update of Wordpress would include a new theme system that would allow users to change themes with a single click or have different themes for different sections of their website. (<a href="https://wordpress.org/news/2005/02/strayhorn/">https://wordpress.org/news/2005/02/strayhorn/</a>)
      </p>

      <p>
        With the 8497 Changeset on July 30, 2008, “theme inheritance” became a full, supported feature in Wordpress (though it was already an idea that people were doing before becoming a part of the main system). This was the seed that would become the child theme hierarchy today. (<a href="https://wordpress.org/news/2008/12/coltrane/">https://wordpress.org/news/2008/12/coltrane/</a>)
      </p>

      <p>
        Before this change, theme inheritance was different than today in that it would “allow you to do was use the templates of one theme (the parent theme) and the stylesheet of another (the child theme)”. After the update, this was changed to the system used nowadays where the user creates a “child theme” that inherits the styles and formats of the parent theme and allows the user to make changes without risking them being removed with a theme update. (<a href="http://archive.extralogical.net/2008/08/theme-inheritance/">http://archive.extralogical.net/2008/08/theme-inheritance/</a>)
      </p>

      <h4><em>Who are the thought leaders behind your topic? (Travis Harvey)</em></h4>
      <p>
        Matt Mullenweg is the founder of Wordpress and the CEO of Automattic, which is the corporation that continues to develop Wordpress. Since he’s the main person behind a lot of Wordpress’ main development decisions, it’s only natural that he would have a strong hand in deciding the main focus of the child theme’s future. (<a href="http://ma.tt/">http://ma.tt/</a> )
      </p>

      <p>
        Ryan Boren is the Lead Developer of Automattic and has been a developer for Wordpress since at least 2005, judging by his blog. He has many posts dating back to that date that also involve Wordpress themes and how they could or should be utilized that can be extended into child themes. (<a href= "http://ryan.boren.me">http://ryan.boren.me</a> and <a href="https://ryan.boren.me/?s=theme">https://ryan.boren.me/?s=theme</a>)
      </p>

      <h4><em>What does the future hold for this topic? What are new developments? (Ryan Matlack)</em></h4>
      
      <p>
        The new “Calypso” back-end user interface will make it easier than ever to navigate the child theme and enact the necessary changes to the site. Thanks to the enhanced REST API, a greater focus is being stressed for JavaScript coding within Wordpress. By de-emphasizing PHP while increasing emphasis on front-end languages, Wordpress will prove even more customizable. This de-emphasis, some Wordpress users estimate, will spark a new wave of site innovation and development, requiring Wordpress developers to increase their JavaScript knowledge. The Customizer is also increasing in its number of possible functions, resulting in a greater suite of theme development options. (<a href="https://premium.wpmudev.org/blog/future-of-wordpress-2016/">https://premium.wpmudev.org/blog/future-of-wordpress-2016/</a>)
      </p>

      <p>
        Each and every new addition to the Wordpress platform in version 4.4.2 (the most current iteration) is detailed here: <a href="https://codex.wordpress.org/Version_4.4.2">https://codex.wordpress.org/Version_4.4.2</a>. Wordpress continues to increase focus on making the Customizer easily accessible and simple to use.
      </p>
  
  <h3>Theme/Child Theme Uses (Ryan Matlack)</h3>
    <h4><em>How will this tool help developers and designers in their craft or process? (Ryan Matlack)</em></h4>
    <p>
      One of the primary ways child themes will help developers is the ability to modify the source files without those changes being wiped out when new theme (or Wordpress) updates occur. Due to how the simple Wordpress updates work, new files are copied over old ones. All changes are also easier track. All the changes made exist in the child theme folder (in the hoster’s back end). If the theme is directly modified, the changes are scattered across a multitude of different file types and locations. If the code happens to get lost in a crash, child themes help by allowing for quick location and eradication of the corrupt code and eradicating. With these advantages, those interested in using Wordpress as a starting point for more advanced coding will make their website-creation easier, better organized, and above all, more secure against crashes. (<a href="http://themefuse.com/child-themes-what-they-are-how-to-use-them-and-why/">http://themefuse.com/child-themes-what-they-are-how-to-use-them-and-why/</a>)
    </p>

  <h3>Research Insights and Further Resources (Ryan Matlack)</h3>
  <h4><em>Insights from your research (Ryan Matlack)</em></h4>
    <ul>
      <li>
        Child themes behaved completely differently (and were even called something different) before they became a full part of Wordpress.
      </li>
      
      <li>
        Before this project, this research team was unaware of hooks and filters and their uses. These provide even more theme flexibility than originally assumed.
      </li>
      
      <li>
        Wordpress is evolving beyond its original intent. With each iteration of the platform, more and more flexibility is being introduced while adding additional learning curves. These evolutions are providing more opportunities for customization and development while also making fine control (in some respects) even harder.
      </li>
      
      <li>
        If a user desires the most control, self-hosting is the most advantageous method for accessing all the customization options Wordpress offers.
      </li>
    </ul>

  <h4><em>Where can information be found about your topic and what kind of information is it (exercises, forums, code repos, etc.)? (Ryan Matlack)</em></h4>
    <p>General Information</p>
    <ul>
      <li>WP Codex - Theme development: <a href="https://codex.wordpress.org/Theme_Development">https://codex.wordpress.org/Theme_Development</a></li>
      <li>WP Codex - How to create a child theme: <a href="http://codex.wordpress.org/Child_Themes">http://codex.wordpress.org/Child_Themes</a></li>
      <li>WP Codex - Plugin API (mainly the hooks and filters sections): <a href="http://codex.wordpress.org/Plugin_API">http://codex.wordpress.org/Plugin_API</a></li>
      <li>Another great overview of child themes and how customization works: <a href="https://www.smashingmagazine.com/2016/01/create-customize-wordpress-child-theme/">https://www.smashingmagazine.com/2016/01/create-customize-wordpress-child-theme/</a></li>
      <li>More information on hooks and filters: <a href=" https://www.tipsandtricks-hq.com/wordpress-action-hooks-and-filter-hooks-an-introduction-4163">https://www.tipsandtricks-hq.com/wordpress-action-hooks-and-filter-hooks-an-introduction-4163</a></li>
      <li>A catalogue of hooks: <a href="http://adambrown.info/p/wp_hooks">http://adambrown.info/p/wp_hooks</a></li>
    </ul>

    <p>Lessons</p>
    <ul>
      <li>Lynda.com lesson on working with child themes: <a href="https://www.lynda.com/WordPress-3-0-tutorials/WordPress-3-Building-Child-Themes/77859-2.html?bm=1">https://www.lynda.com/WordPress-3-0-tutorials/WordPress-3-Building-Child-Themes/77859-2.html?bm=1</a></li>
      <li>Various theme tutorials: <a href="http://www.thedesignwork.com/wordpress-theme-development-tutorials/">http://www.thedesignwork.com/wordpress-theme-development-tutorials/</a></li>
      <li>An overview presentation on Wordpress Theme Customization: <a href="https://prezi.com/-iikf2mo1kix/introduction-to-wordpress-child-themes-filters-actions-and-frameworks/">https://prezi.com/-iikf2mo1kix/introduction-to-wordpress-child-themes-filters-actions-and-frameworks/</a> (Travis Harvey)</li>
    </ul>

    <p>Forums</p>
    <ul>
      <li>Wordpress official forums on themes and templates: <a href="https://wordpress.org/support/forum/themes-and-templates">https://wordpress.org/support/forum/themes-and-templates</a></li>
    </ul>

    <p>Code</p>
    <ul>
      <li>A quick search on GitHub yields numerous coding options: <a href="https://github.com/search?l=php&q=Wordpress+child+themes&ref=searchresults&type=Code&utf8=✓">https://github.com/search?l=php&q=Wordpress+child+themes&ref=searchresults&type=Code&utf8=✓</a></li>
    </ul>

<h3>Conclusion (Ryan Matlack)</h3>
  <p>
    Wordpress is an incredible website platform that evolves constantly. The multitude of resources, coupled with the company's own efforts to make elements easier to customize, point toward a revolution in web development. This research team looks to the future of Wordpress theme development and customization with unbridled optimism and boundless excitement.
  </p>

</body>
<footer>
</footer>
</html>