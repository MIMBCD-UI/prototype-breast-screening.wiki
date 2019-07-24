<img src="https://github.com/BreastScreening/meta/blob/master/banners/user_research_800x200.png?raw=true" width="100%" />

Our User Research (UR) focuses on understanding user behaviors, needs, and motivations through observation techniques, task analysis, and other feedback methodologies among several clinical setups.  We follow the process of understanding the impact of design on a clinician's audience. The types of user research that we are performing will depend on the type of [prototype](https://github.com/MIMBCD-UI/meta/wiki/Prototypes), [timeline](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#user-test-evaluations-), and [environment](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment).

# Index

- [Tracking Users](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#tracking-users-)

  - [Related Issues](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#related-issues-)

- [User Test Evaluations](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#user-test-evaluations-)


# Tracking Users [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

The focus on the [UX goals](https://www.nngroup.com/articles/ux-goals-analytics), to drive analytics measurement plans, rather than tracking superficial metrics, provide us core goal identification, of a design, to meaningfully measure it. These [UX goals](https://www.nngroup.com/articles/ux-goals-analytics) should remain at the forefront when choosing how to measure the success of a design. Rather than jumping directly to what may be simple to track, these [UX goals](https://www.nngroup.com/articles/ux-goals-analytics) are critical to meaningful measurement. Therefore, we use several *trackers* in our solution and listed below.

List of used *trackers*:

- [Hotjar](https://www.hotjar.com)

- [FullStory](https://www.fullstory.com)

- [Google Analytics](https://analytics.google.com)

- [LogRocket](https://logrocket.com)

- [Matomo (Piwik)](https://matomo.org)

- [Heat-Map.co](http://heat-map.co)

#### Matomo (Piwik)

The [Matomo (Piwik)](https://matomo.org) tracker has a full range of features that allow us to evaluate the entire clinician-journey of everyone who visits our platform. There is no other tool that offers such a complete range of features like this. We can connect to our [Matomo Analytics account](https://breastscreening.matomo.cloud/) to access the project [dashboard](https://breastscreening.matomo.cloud/index.php?module=CoreHome&action=index&idSite=1&period=day&date=yesterday#?idSite=1&period=day&date=yesterday&category=Dashboard_Dashboard).

Username: `mimbcd.ui`

All we need to do is to feed it with some data by embedding the following tracking code into our platform, right before the `</head>` tag or in a `.js` file:

```
<!-- Matomo -->
  var _paq = window._paq || [];
  /* tracker methods like "setCustomDimension" should be called before "trackPageView" */
  _paq.push(['trackPageView']);
  _paq.push(['enableLinkTracking']);
  (function() {
    var u="https://breastscreening.matomo.cloud/";
    _paq.push(['setTrackerUrl', u+'matomo.php']);
    _paq.push(['setSiteId', '1']);
    var d=document, g=d.createElement('script'), s=d.getElementsByTagName('script')[0];
    g.type='text/javascript'; g.async=true; g.defer=true; g.src=u+'matomo.js'; s.parentNode.insertBefore(g,s);
  })();
<!-- End Matomo Code -->
```

For some further customization of our tracking code, the [JavaScript Tracking Client guide](https://developer.matomo.org/guides/tracking-javascript-guide) might be helpful. Nevertheless, it is recommended for having a look at the [User Guides](https://matomo.org/docs/) and [FAQs](https://matomo.org/faq/) to learn more about all the many features.

### Related Issues [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [Hotjar Add Require](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/68)

- [New Tracker: Install LogRocket](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/101)

- [New Tracker: Install Heat-Map.co](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/102)

- [New Tracker: Install Matomo](https://github.com/MIMBCD-UI/prototype-breast-screening/issues/103)

# User Test Evaluations [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

When reporting results from a user test, we should focus primarily on our findings and recommendations that are differentiated by levels of severity. Including the pertinent information from the test plan and presenting just enough details so that the method is identifiable. By keeping the sections short, we shell use tables to display the metrics and use visual examples to demonstrate problem areas, when possible. The following list is presenting the resources of our [User Test Evaluations](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#user-test-evaluations).

<img src="https://assets.usertesting.com/assets/ut_marketing/global/UT-Logo-2018.png" />

List of User Test Evaluations resources:

## Test 1 (ISS2017) [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [User Results Spreadsheet](https://docs.google.com/spreadsheets/d/1Bl40HBTDyVWLSAbriMrOC2cjCHujF0nWkzSeqZAOKF4/edit?usp=sharing)

- [User Test Analysis (UTA)](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/EhP36j981dRKlxm5TTAY13IB1XUuzSyXOrvV4-JOISgZOQ?e=ZzUlBC)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-brain)

## Test 2 (Pre-Master Thesis) [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [User Test Analysis (UTA)](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/EvtclnVQZPFOpLUiVU3nvmABH4FfUHEDHFln33HbqUdOig?e=I7bZJd)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-breast/tree/master/samples/test_2)

## Test 3 (Post-Master Thesis) [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [User Test Analysis (UTA)](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/EvTuVe-jyClHgNYUvCXJ1YYBUIYAKlFdjOwCDU1X5F71Kw?e=9IC0Dy)

- [User Results Spreadsheet](https://docs.google.com/spreadsheets/d/1WwbvDO5Iz39Jr6H2ZzPth1o9DqhmpQz10Vtao7rvjfQ/edit?usp=sharing)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-breast/tree/master/samples/test_3)

## Test 4: Single-Modality vs Multi-Modality [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [Single-Modality vs Multi-Modality Image Source](https://www.lucidchart.com/invitations/accept/2f648ad6-5dcf-4f66-b4b2-b417a7ef4d85) (View)

- [User Test Analysis (UTA)](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/Ek_ljuXJKxhAu8CJu2dYLFABx4cMqzmiuwRAMxp073q4Og?e=kRFUaX)

- [User Results Spreadsheet](https://docs.google.com/spreadsheets/d/1CoPLONnINdBWryGs7SBRuPZA-DnQ0t_yzx3u8ym0UoI/edit?usp=sharing)

- [Testing Guide](https://github.com/MIMBCD-UI/testing-guide-breast/tree/master/samples/test_4)

- [Radiology Room Workflow Report](https://github.com/MIMBCD-UI/research-reports/tree/master/hospital-meetings/report_5)

- [BIRADS Survey](https://github.com/MIMBCD-UI/survey-birads/tree/master/samples/test_4) ([ResearchGate](https://www.researchgate.net/publication/325154275_In_Breast_Cancer_Diagnosis_the_BIRADS_Survey_document_is_a_simple_seven-item_breast_severity_scale_This_document_aims_to_measure_the_severity_and_findings_of_the_mammogram_screening_into_well-defined_?showFulltext=1&linkId=5afb0463458515c00b6cb793))

- [Single-Modality Prototype](https://github.com/MIMBCD-UI/prototype-single-modality)

- [Multi-Modality Prototype](https://github.com/MIMBCD-UI/prototype-multi-modality) ([v1.0.1-alpha](https://github.com/MIMBCD-UI/prototype-multi-modality/releases/tag/v1.0.1-alpha))

- [New Classifier System Report](https://github.com/mida-project/meeting-reports/tree/master/advisorship/report_2)

- [Demographic Questionnaires](https://docs.google.com/forms/d/1cGmaCGZjeLJhUl_My2wxJ7gcpm7vQRxYhds6Ys0NoSc/edit?usp=sharing) (Edit)

- [BIRADS Questionnaires](https://docs.google.com/forms/d/1fjX_xz_Hii30JbyAebQ5rsOE1h6Yjdue8DiL5-OI0p0/edit?usp=sharing) (Edit)

- [Consent Form 2](https://docs.google.com/document/d/1P11uCoYTTGVjq7T9ON_oicH71a9DwacX46Bca_2noXI/edit?usp=sharing) (View)

- [Single-Modality vs Multi-Modality: Both Views & Assistant](https://www.lucidchart.com/invitations/accept/018e27fc-fbf7-4c4b-8411-e11989262c6f) (View)

- [[Kaggle] UTA4: Single-Modality vs Multi-Modality](https://www.kaggle.com/MIMBCD-UI/uta4-sm-vs-mm-sheets)

- [[Kaggle] UTA4: Single-Modality vs Multi-Modality (Nameless)](https://www.kaggle.com/MIMBCD-UI/uta4-sm-vs-mm-sheets-nameless)

- [UTA4 for Single-Modality vs Multi-Modality:
Clinician Nameless Dataset for Medical Imaging Assistance in Breast Cancer Diagnosis](https://www.overleaf.com/read/vrqtsrvxjqgg) (View)

## Test 4: Assistant (CHI2019) [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [Testing Guide](https://github.com/mida-project/testing-guide-breast/tree/master/samples/test_4_assistant)

- [Assistant Image Source](https://www.lucidchart.com/invitations/accept/571dbe62-4f13-445a-b699-2496fa445ea5) (View)

- [Multi-Modality Prototype](https://github.com/MIMBCD-UI/prototype-multi-modality) ([v1.0.1-alpha](https://github.com/MIMBCD-UI/prototype-multi-modality/releases/tag/v1.0.1-alpha))

- [BreastScreening Multi-Modality Assistant Prototype](https://github.com/mida-project/prototype-multi-modality-assistant) ([v1.0.1-alpha](https://github.com/mida-project/prototype-multi-modality-assistant/releases/tag/v1.0.1-alpha))

## Test 5: Multi-Classifier Prototype [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [Interview Screen Recordings](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/EhEy53PswVtDpGJlE9W4fxYBQxY-ItXmyrUPSplR2qk1Jw?e=OrlQAb)

- [Co-Variables Multi-Classifier Prototype](https://github.com/mida-project/prototype-multi-classifier)

## Test 6: First Functional Co-Variables Classifier [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [Interview Screen Recordings](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/EqqC2u5U4XNGoiHmjeR2WvEBASy16wmJsjPd1OVtpGkoew?e=Y5ritR)

- [Co-Variables Multi-Classifier Prototype](https://github.com/mida-project/prototype-multi-classifier)

## Test 7: Multi-Modality vs Assistant (CHI2020) [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/User-Research#index)

- [Testing Guide](https://github.com/mida-project/testing-guide-breast/tree/master/samples/test_7)

- [Multi-Modality Prototype](https://github.com/MIMBCD-UI/prototype-multi-modality) ([v1.0.1-alpha](https://github.com/MIMBCD-UI/prototype-multi-modality/releases/tag/v1.0.1-alpha))

- [BreastScreening Multi-Modality Assistant Prototype](https://github.com/mida-project/prototype-multi-modality-assistant) ([v1.2.0-alpha](https://github.com/mida-project/prototype-multi-modality-assistant/releases/tag/v1.2.0-alpha))

- [Tobii Eye Tracker 4C Naïve Solution](https://github.com/mida-project/eye-tracker-naive)

- [Meeting Advisors for Future Work and CHI2020 Introduction Presentation](https://docs.google.com/presentation/d/1AcIc-DvHzmPQVsVWu5LYdqwfC4NAPoARLS1aGlSwQXc/edit?usp=sharing) (View)

- [NASA-TLX Survey](https://github.com/MIMBCD-UI/nasa-tlx)

- [SUS Survey](https://github.com/MIMBCD-UI/sus)

- [DOTS Survey](https://github.com/mida-project/dots)

- [Anonymous Patient ID Conversion Data Spreadsheet](https://docs.google.com/spreadsheets/d/1afV9srs525IVaHlLsJUrFuzyVBxby1wp9Q2v5Fg7UNE/edit?usp=sharing) (View)

- [Healthcare Decision Systems](https://drive.google.com/file/d/1idA4kin-b8jpicM1L-0EsbQRtCkoAmsI/view?usp=sharing) (View)

- [Non-Curated User Results](https://docs.google.com/spreadsheets/d/1jgUcxQj5dt1ftaoc73sYkdWlrlvTvhyEeYUEifEaEik/edit?usp=sharing) (View)

- [Curated User Results](https://docs.google.com/spreadsheets/d/1Bnjqj8VfJWg2tw-0NZ2oYDf8C9zj5MlwxXjTDtnTL0c/edit?usp=sharing) (View)

- [User Screen Recordings](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/Er5hDJw6QgFNmHP8I6KBzSMBp-AmPElaHUHutaCXu5-DNA?e=GLRfRn)

- [User Eye Tracking Streams](https://ulisboa-my.sharepoint.com/:f:/g/personal/francisco_calisto_office365_ulisboa_pt/EkLCMMuTP7FElbsfCyafUrgBWl7A-Z6u0YcoctocD8HzLw?e=4OkILq)

- [[SMMM] Q3: User Characterization Form](https://docs.google.com/forms/d/e/1FAIpQLSdlBqmAMcI0khoPpFQyPBrt7utr8ADJrVjA_azcwp2EZDIPjw/viewform?usp=sf_link)

- [[SMMM] Q3: User Characterization Raw Responses](https://docs.google.com/spreadsheets/d/1MctQedR-YEB4ufLBSR-AcKFdH1iNYU7T2AaB9i5ugYc/edit?usp=sharing)