---
layout: page
title: "Home"
class: home
---

<h1>Hi, I'm Hongbin Na</h1>

<div class="columns" markdown="1">

<div class="intro" markdown="1">
I am an AI researcher trained at the [Australian AI Institute](https://www.uts.edu.au/research/australian-artificial-intelligence-institute) at <img class="inline-logo" src="/images/logos/uts.svg" alt="UTS">[University of Technology Sydney](https://www.uts.edu.au/) (MSc by Research, affiliated with the <img class="inline-logo" src="/images/logos/utsnlp.png" alt="UTS NLP">[UTS NLP Group](https://utsnlp.github.io/)), and a Founding Board Director of <img class="inline-logo" src="/images/logos/evalscience.svg" alt="EvalScience">[EvalScience, Inc.](https://evalscience.org/), a US 501(c)(3) nonprofit establishing open evaluation standards for AI agents. At UTS, I was advised by [Ling Chen](https://profiles.uts.edu.au/Ling.Chen) and [Tao Shen](https://scholar.google.com/citations?user=SegyX9AAAAAJ&hl=en) (Oracle), and work closely with [John Torous](https://connects.catalyst.harvard.edu/Profiles/display/Person/109089) (Harvard), [Sophia Ananiadou](https://scholar.google.com/citations?user=quhi-K0AAAAJ&hl=en) (University of Manchester), and [Shaoxiong Ji](https://shaoxiongji.github.io/) (ELLIS Institute Finland).

My research focuses on Natural Language Processing (NLP), clinical dialogue systems, and rigorous evaluation standards for large language models (LLMs) and AI agents across mental health care and professional knowledge work. My publications have received 1,100+ citations on [Google Scholar](https://scholar.google.com/citations?user=mxK_3hYAAAAJ) (including two Clarivate Web of Science <i class="fas fa-trophy inline-trophy" aria-hidden="true"></i> Top 1% Highly Cited Papers) and have been cited in official government policy reports and clinical guidelines in the United States, the Netherlands, and Austria.

I’m always open to collaborating with graduate and undergraduate students, particularly **beginners** and **underrepresented researchers**. Feel free to reach out if you’d like to connect or chat! 😊

</div>

<div class="me" markdown="1">
<picture>
  <img
    src='images/GeminiGeneratedProfile.png'
    alt='Hongbin Na'
    style='max-width: 100%; height: auto;'>
</picture>

{:.no-list}
* <a href="mailto:{{ site.email }}">{{ site.email }}</a>
* <a href="mailto:{{ site.secondary_email }}" class="secondary-email">{{ site.secondary_email }}</a>
* <a href="mailto:{{ site.tertiary_email }}" class="secondary-email">{{ site.tertiary_email }}</a>
</div>

</div>

<div class="impact-section">
  <h2>Policy, Guidelines &amp; Media Impact</h2>
  <table class="impact-table">
    <tbody>
      <tr>
        <td class="impact-label">Policy</td>
        <td>
          Cited by the <img class="inline-logo" src="/images/logos/hhs.png" alt="US HHS"><a href="https://library.samhsa.gov/sites/default/files/ai-mental-health-services-pep26-01-003.pdf#page=32">US Dept. of Health &amp; Human Services (SAMHSA)</a> (Ref. 12),
          the <img class="inline-logo" src="/images/logos/nl_gov.png" alt="Dutch Ministry of Health"><a href="https://open.overheid.nl/documenten/9a16c4ca-25cc-40cd-9947-96bb1acb3239#page=118">Dutch Ministry of Health, Welfare and Sport</a> (Ref. 173),
          and the <img class="inline-logo" src="/images/logos/at_parl.png" alt="Austrian Parliament"><a href="https://www.parlament.gv.at/dokument/fachinfos/zukunftsthemen/FTA-Monitoring-Bericht_Mai_2026.pdf#page=56">Austrian Parliament</a> (p. 56).
        </td>
      </tr>
      <tr>
        <td class="impact-label">Guidelines</td>
        <td>
          Cited in the <img class="inline-logo" src="/images/logos/apa.png" alt="APA"><a href="https://www.apa.org/topics/artificial-intelligence-machine-learning/health-advisory-ai-chatbots-wellness-apps-mental-health.pdf#page=13">American Psychological Association (APA) <em>Health Advisory on Generative AI Chatbots</em></a> (Ref. 75).
        </td>
      </tr>
      <tr>
        <td class="impact-label">Media</td>
        <td>
          Covered in <img class="inline-logo" src="/images/logos/theconversation.png" alt="The Conversation"><a href="https://theconversation.com/the-danger-of-confusing-ai-mental-health-support-with-therapy-285431">The Conversation (EN)</a> / <a href="http://ct.moreover.com/?a=57900532962&amp;p=1pl&amp;v=1&amp;x=GmPfFxiJp5aY0gtw-rfueg">(ES)</a>
          and <img class="inline-logo" src="/images/logos/psychologytoday.png" alt="Psychology Today"><a href="https://www.psychologytoday.com/us/blog/fearless-you/202604/why-chatbots-cant-replace-your-therapist">Psychology Today</a>;
          referenced on English <img class="inline-logo" src="/images/logos/wikipedia.png" alt="Wikipedia"><a href="https://en.wikipedia.org/wiki/AI_therapist">Wikipedia (<em>"AI therapist"</em>)</a>.
        </td>
      </tr>
      <tr>
        <td class="impact-label">Standards</td>
        <td>
          <img class="inline-logo" src="/images/logos/evalscience.svg" alt="EvalScience"><a href="https://evalscience.org/">EvalScience, Inc. (US 501(c)(3))</a> &middot;
          <a href="https://evalscience.org/2026fall-nyc/">AES Symposium 2026 (NYC)</a> &middot;
          <a href="https://psydefdetect-shared-task.github.io/">PsyDefDetect @ BioNLP-ACL 2026</a> &middot;
          <a href="https://evalscience.org/events/chi-2027-workshop/">CHI 2027 Workshop</a>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<div class="news-travel" markdown="1">

<div class="news" markdown="1">
## News

<ul>
{% for news in site.data.news limit:10 %}
  {% include news.html news=news %}
{% endfor %}
</ul>

</div>

<div class="travel" markdown="1">
## Travel

<table>
<tbody>
{% assign future_travel = site.data.travel | where_exp:'item','item.start == null' %}
{% for travel in future_travel %}
  {% include travel.html travel=travel %}
{% endfor %}
{% assign sorted_travel = site.data.travel | where_exp:'item','item.start' | sort: 'start' | reverse %}
{% for travel in sorted_travel limit:10 %}
  {% include travel.html travel=travel %}
{% endfor %}
</tbody>
</table>

</div>

</div>

<div class="selected-pubs pubs home-pubs">
  <div class="section-header-row">
    <h2>Selected Publications</h2>
    <a class="view-all-link" href="{{ '/publications/' | relative_url }}">Full list ({{ site.publications | size }} papers) &rarr;</a>
  </div>
  {% assign highlighted_pubs = site.publications | where: "highlight", true | sort: "cv_order" | reverse %}
  {% for pub in highlighted_pubs %}
    {% include publication.html pub=pub %}
  {% endfor %}
</div>

<div class="quote-section" markdown="1">
> "Let's beat these illnesses with research, but also by creating a world in which nobody feels reluctant to talk openly."
>
> *— Felix Hill*
</div>
