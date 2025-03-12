# Welcome to the cio-nebraska wiki!

we'll use the AEMDemos Sharepoint for the Summit demo.
But I think we should tell the customer to start on setting that up in the meantime, as IT depts can be slow.

### Page URLs to migrate for Summit

404 page: https://final--cio-nebraska--aemdemos.aem.page/404



<body link=blue vlink=purple>


Original site | New site
-- | --
https://cio.nebraska.gov/ | https://final--cio-nebraska--aemdemos.aem.page/
https://cio.nebraska.gov/contact/index.html | https://final--cio-nebraska--aemdemos.aem.page/contact
https://cio.nebraska.gov/contact/webmaster.php | https://final--cio-nebraska--aemdemos.aem.page/contact/webmaster-php
https://cio.nebraska.gov/news/index.html | https://final--cio-nebraska--aemdemos.aem.page/news
https://cio.nebraska.gov/news/serv-announcements/index.html | https://final--cio-nebraska--aemdemos.aem.page/news/serv-announcements
https://cio.nebraska.gov/rates/ | https://final--cio-nebraska--aemdemos.aem.page/rates
https://cio.nebraska.gov/recognition/index.html | https://final--cio-nebraska--aemdemos.aem.page/recognition
https://cio.nebraska.gov/servicedesk/feedback/feedback.php | https://final--cio-nebraska--aemdemos.aem.page/servicedesk/feedback/feedback-php
https://cio.nebraska.gov/servicedesk/forms/problem.php | https://final--cio-nebraska--aemdemos.aem.page/servicedesk/forms/problem-php
https://cio.nebraska.gov/servicedesk/forms/service.php | https://final--cio-nebraska--aemdemos.aem.page/servicedesk/forms/service-php
https://cio.nebraska.gov/servicedesk/index.html | https://final--cio-nebraska--aemdemos.aem.page/servicedesk
https://cio.nebraska.gov/servicedesk/metrics/metrics.html | https://final--cio-nebraska--aemdemos.aem.page/servicedesk/metrics/metrics
https://cio.nebraska.gov/news/reports/index.html | https://final--cio-nebraska--aemdemos.aem.page/news/reports
https://cio.nebraska.gov/about/about-ocio.html | https://final--cio-nebraska--aemdemos.aem.page/about/about-ocio
  |  



</body>

These are the routes I have set up, the top level one is the one I’m not 100% sure about, I had to do a catch-all on that so the css and js would work:
"Routes": {
      "defaultRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/{**catch-all}"
        }
      },
      "aboutRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/about/{**catch-all}"
        }
      },
      "draftsRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/drafts/{**catch-all}"
        }
      },
      "fragmentsRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/fragments/{**catch-all}"
        }
      },
      "iconsRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/icons/{**catch-all}"
        }
      },
      "newsRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/news/{**catch-all}"
        }
      },
      "ratesRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/rates/{**catch-all}"
        }
      },
      "recognitionRoute": {
        "ClusterId": "newSiteCluster",
        "Match": {
          "Path": "/recognition/{**catch-all}"
        }