---
layout: longy
title: "About"
---

# About Me

This page should have everything you might reasonably want to know about me:

1. [CV][]
1. [Bio][]
1. [Profile photo][]
1. [Published papers][]

If none of these appear to address your needs, please [contact me][contact].

[CV]: #cv
[bio]: #bio
[profile photo]: #profile-photo
[published papers]: #published-papers


# CV
You'll find my curriculum vitae on the navigation bar, or [here][cvurl].

[cvurl]: {{ site.cvurl }}






# Bio

If you're looking for a bio, here's a **short bio**:

> Ali is a PhD student at the University of Texas, studying how people resist, work around, or escape systems of algorithmic & administrative harm or violence.

A **longer bio** is available here:

> Ali Alkhatib is a PhD student Department of Information Studies the University of Texas at Austin.
> He studies how people make sense of algorithmic systems and technologies connected to those systems,
> as well as why and how people resist, work around, and escape systems.
> 
> Ali was the director of the Center for Applied Data Ethics at the University of San Francisco.
> He has been profiled in *Offscreen Magazine* and *Business Insider*.
> His work is currently supported by the Harrington Graduate Fellowship.

---

# Profile photo

If you need to use a photo, this should work:


<img class="col-12 img-fluid m-sm-2 m-2 float-start" src="/content/ali_profile_3k_sq_compressed.jpg">

---

If you're looking for a bio somewhere between the short version and the long version (or longer), please [reach out][contact].
Similarly, if you need a higher-resolution, newer, or otherwise different image, please [reach out][contact].

<!-- <img class="float-left px-2 img-fluid" src="/content/ali_profile_3k_sq_compressed.jpg" srcset="/content/ali_profile_1k_sq_compressed.jpg 1000w, /content/ali_profile_3k_sq_compressed.jpg 3000w" alt="profile photo of Ali Alkhatib"> -->





<script>
window.onload=function(){
  var btns = document.querySelectorAll("button");
  var clipboard = new Clipboard(btns);
}
</script>




# Published papers

*This list may not be comprehensive.*

---


<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
    <!-- <i class="fa-solid fa-trophy"></i> -->
To Live in Their Utopia: Why Algorithmic Systems Create Absurd Outcomes</span>
</div>
    </div>
  <div class="row">
    <div class="col fst-italic">CHI 2021</div>
  </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>
The promise AI's proponents have made for decades is one in which our needs are predicted, anticipated, and met - often before we even realize it. Instead, algorithmic systems, particularly AIs trained on large datasets and deployed to massive scales, seem to keep making the wrong decisions, causing harm and rewarding absurd outcomes. Attempts to make sense of why AIs make wrong calls in the moment explain the instances of errors, but how the environment surrounding these systems precipitate those instances remains murky. This paper draws from anthropological work on bureaucracies, states, and power, translating these ideas into a theory describing the structural tendency for powerful algorithmic systems to cause tremendous harm. I show how administrative models and projections of the world create marginalization, just as algorithmic models cause representational and allocative harm. This paper concludes with a recommendation to avoid the absurdity algorithmic systems produce by denying them power.
      </p>
    </div>
  </div>
  <div class="row">
  <div class="col">
      <a href="https://dl.acm.org/doi/10.1145/3411764.3445740" class="btn h-100  align-items-center d-flex justify-content-center btn-dark w-100">DOI</a>
    </div>
    <div class="col">
      <a href="/papers/chi/utopia/utopia.pdf" class="btn h-100  align-items-center d-flex justify-content-center btn-primary w-100">paper (pdf)</a>
    </div>
    <div class="col">
      <a href="https://www.youtube.com/watch?v=ClGIosevT0Y" class="btn h-100  align-items-center d-flex justify-content-center btn-danger w-100">presentation (video)</a>
    </div>
<div class="col">
<button class="btn btn-secondary h-100 w-100 citations" data-clipboard-target="#utopia-bibtex">
  copy bibtex
</button>
</div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control"  rows="5" id="utopia-bibtex"  style="font-family:monospace;font-size:9px;resize:none;">
@inproceedings{AlkhatibUtopia2021,
author = {Alkhatib, Ali},
title = {To Live in Their Utopia: Why Algorithmic Systems Create Absurd Outcomes},
year = {2021},
isbn = {9781450380966},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3411764.3445740},
doi = {10.1145/3411764.3445740},
booktitle = {Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems},
articleno = {95},
numpages = {9},
keywords = {Artificial Intelligence, Street-Level Algorithms, HCI},
location = {Yokohama, Japan},
series = {CHI '21}
}</textarea>
</div>
</div>
</div>

----

<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
We Need to Talk About Digital Contact Tracing
</span>
</div>
    </div>
  <div class="row">
    <div class="col fst-italic">ACM Interactions XXVII.4 July - August 2020</div>
  </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>
Recently, Apple and Google discussed developing and distributing a digital contact-tracing system that will inform people when they've been exposed to someone who's contracted Covid-19, and communicate to people that they've been exposed to you if you later test positive yourself. Apple has since deployed a beta of iOS 13 with the first parts of this system exposed to developers and users. At the time of this writing in late April and early May, we're desperate for information and weary from not knowing who's caught Covid-19, who's still vulnerable, who gets it worse and why, or even how to treat it. We're desperate for any information we can get our hands on. This proposal by Apple and Google promises some information that we can finally dig into. Unfortunately, this system of digital tracing isn't going to work, and we need to stop the plan before it gets off the ground.
      </p>
    </div>
  </div>
  <div class="row">
    <div class="col">
      <a href="https://dl.acm.org/doi/10.1145/3404205" class="btn h-100  align-items-center d-flex justify-content-center btn-dark w-100">DOI</a>
    </div>
    <div class="col">
      <a href="/content/dct.pdf" class="btn h-100  align-items-center d-flex justify-content-center btn-primary w-100">paper (pdf)</a>
    </div>
    <div class="col">
      <a href="https://ali-alkhatib.com/blog/digital-contact-tracing" class="btn h-100  align-items-center d-flex justify-content-center btn-info w-100">blog post</a>
    </div>
<div class="col">
<button class="btn btn-secondary h-100 w-100 citations" data-clipboard-target="#dct">
  copy bibtex
</button>
</div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control"  rows="5" id="dct"  style="font-family:monospace;font-size:9px;resize:none;">
@article{10.1145/3404205,
author = {Alkhatib, Ali},
title = {We Need to Talk about Digital Contact Tracing},
year = {2020},
issue_date = {July - August 2020},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
volume = {27},
number = {4},
issn = {1072-5520},
url = {https://doi.org/10.1145/3404205},
doi = {10.1145/3404205},
journal = {Interactions},
month = jul,
pages = {84–89},
numpages = {6}
} </textarea>
</div>
</div>
</div>

----

<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
    <i class="fa-solid fa-trophy"></i>
Street-Level Algorithms: A Theory At The Gaps Between Policy and Decisions</span>
</div>
    </div>
  <div class="row">
    <div class="col fst-italic">CHI 2019</div>
  </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>Errors and biases are earning algorithms increasingly malignant reputations in society. A central challenge is that algorithms must bridge the gap between high-level policy and on-the-ground decisions, making inferences in novel situations where the policy or training data do not readily apply. In this paper, we draw on the theory of <span class="fst-italic">street-level bureaucracies</span>, how human bureaucrats such as police and judges interpret policy to make on-the-ground decisions. We present by analogy a theory of <span class="fst-italic">street-level algorithms</span>, the algorithms that bridge the gaps between policy and decisions about people in a socio-technical system. We argue that unlike street-level bureaucrats, who reflexively refine their decision criteria as they reason through a novel situation, street-level algorithms at best refine their criteria only after the decision is made. This loop-and-a-half delay results in illogical decisions when handling new or extenuating circumstances. This theory suggests designs for street-level algorithms that draw on historical design patterns for street-level bureaucracies, including mechanisms for self-policing and recourse in the case of error.</p>
    </div>
  </div>
  <div class="row">
      <div class="col">
      <a href="https://dl.acm.org/doi/10.1145/3290605.3300760" class="btn h-100  align-items-center d-flex justify-content-center btn-dark w-100">DOI</a>
    </div>
    <div class="col">
      <a href="/papers/chi/street-level_algorithms/street-level_algorithms.pdf" class="btn h-100  align-items-center d-flex justify-content-center btn-primary w-100">paper (pdf)</a>
    </div>
    <div class="col">
      <a href="/papers/chi/street-level_algorithms/presentation/presentation.pdf" class="btn h-100  align-items-center d-flex justify-content-center btn-success w-100">presentation (pdf)</a>
    </div>
<div class="col">
<button class="btn btn-secondary h-100 w-100 citations" data-clipboard-target="#streetlevelalgos">
  copy bibtex
</button>
</div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control" rows="5" id="streetlevelalgos"  style="font-family:monospace;font-size:9px;resize:none;">
@inproceedings{Alkhatib:2019:SAT:3290605.3300760,
    author = {Alkhatib, Ali and Bernstein, Michael},
    title = {Street-Level Algorithms: A Theory at the Gaps Between Policy and Decisions},
    booktitle = {Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems},
    series = {CHI '19},
    year = {2019},
    isbn = {978-1-4503-5970-2},
    location = {Glasgow, Scotland Uk},
    pages = {530:1--530:13},
    articleno = {530},
    numpages = {13},
    url = {http://doi.acm.org/10.1145/3290605.3300760},
    doi = {10.1145/3290605.3300760},
    acmid = {3300760},
    publisher = {ACM},
    address = {New York, NY, USA},
    keywords = {artificial intelligence, street-level algorithms, street-level bureaucracies},
} </textarea>
</div>
</div>
</div>


----

<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
    <!-- <i class="fa-solid fa-trophy"></i> -->
Laying Groundwork For a Worker-Centric Peer Economy
</span>
</div>
    </div>
  <div class="row">
    <div class="col fst-italic">arXiv</div>
  </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>The "gig economy" has transformed the ways in which people work, but in many ways these markets stifle the growth of workers and the autonomy and protections that workers have grown to expect. We explored the viability of a "worker-centric peer economy" — a system wherein workers benefit as well as consumers — and conducted ethnographic field work across fields ranging from domestic labor to home health care.</p>
      <p>We discovered seven facets that system designers ought to consider when designing a labor market for "gig workers," consisting principally of the following: constructive feedback, assigning work fairly, managing customer expectations, protecting vulnerable workers, reconciling worker identities, assessing worker qualifications, & communicating worker quality. We discuss these considerations and provide guidance toward the design of a mutually beneficial market for gig workers.</p>
    </div>
  </div>
  <div class="row">
   <div class="col">
      <a href="https://arxiv.org/abs/1807.08189" class="btn h-100  align-items-center d-flex justify-content-center btn-dark w-100">DOI</a>
    </div>
    <div class="col">
      <a href="//arxiv.org/pdf/1807.08189" class="btn h-100  align-items-center d-flex justify-content-center btn-primary w-100">paper (pdf)</a>
    </div>
    <!-- <div class="col">
      <a href="#" class="btn h-100  align-items-center d-flex justify-content-center btn-success w-100">presentation (pdf)</a>
    </div> -->
<div class="col">
<button class="btn btn-secondary h-100 w-100 citations" data-clipboard-target="#groundwork">
  copy bibtex
</button>
</div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control"  rows="5" id="groundwork"  style="font-family:monospace;font-size:9px;resize:none;">
@article{layingGroundwork,
  author    = {Ali Alkhatib and
               Justin Cranshaw and
               Andr{\'{e}}s Monroy{-}Hern{\'{a}}ndez},
  title     = {Laying Groundwork for a Worker-Centric Peer Economy},
  journal   = {CoRR},
  volume    = {abs/1807.08189},
  year      = {2018},
  url       = {http://arxiv.org/abs/1807.08189},
  archivePrefix = {arXiv},
  eprint    = {1807.08189},
  timestamp = {Mon, 13 Aug 2018 16:48:39 +0200},
  biburl    = {https://dblp.org/rec/bib/journals/corr/abs-1807-08189},
  bibsource = {dblp computer science bibliography, https://dblp.org}
}</textarea>
</div>
</div>
</div>


----

<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
<i class="fa-solid fa-award"></i>
Examining Crowd Work and Gig Work Through The Historical Lens of Piecework
</span>
</div>
    </div>
  <div class="row">
    <div class="col fst-italic">CHI 2017</div>
  </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>
        The internet is empowering the rise of crowd work, gig work, and other forms of on-demand labor. A large and growing body of scholarship has attempted to predict the socio-technical outcomes of this shift, especially addressing three questions: 1) What are the complexity limits of on-demand work?, 2) How far can work be decomposed into smaller microtasks?, and 3) What will work and the place of work look like for workers? In this paper, we look to the historical scholarship on piecework — a similar trend of work decomposition, distribution, and payment that was popular at the turn of the 20th century — to understand how these questions might play out with modern on-demand work. We identify the mechanisms that enabled and limited piecework historically, and identify whether on-demand work faces the same pitfalls or might differentiate itself. This approach introduces theoretical grounding that can help address some of the most persistent questions in crowd work, and suggests design interventions that learn from history rather than repeat it.
      </p>
    </div>
  </div>
  <div class="row h-100">
  <div class="col">
      <a href="https://dl.acm.org/doi/10.1145/3025453.3025974" class="h-100  align-items-center d-flex justify-content-center btn btn-dark w-100">DOI</a>
    </div>
    <div class="col">
      <a href="/papers/chi/piecework/pn4226.pdf" class="h-100  align-items-center d-flex justify-content-center btn btn-primary w-100">paper (pdf)</a>
    </div>
    <div class="col">
      <a href="/papers/chi/piecework/pn4226.html" class="h-100  align-items-center d-flex justify-content-center btn btn-primary w-100">paper (html)</a>
    </div>
    <div class="col">
      <a href="/papers/chi/piecework/presentation/presentation.pdf" class="h-100  align-items-center d-flex justify-content-center btn btn-success w-100">presentation (pdf)</a>
    </div>
    <div class="col">
    <button class="h-100  align-items-center d-flex justify-content-center btn btn-secondary w-100 citations" data-clipboard-target="#piecework">
      copy bibtex
    </button>
    </div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control"  rows="5" id="piecework"  style="font-family:monospace;font-size:9px;resize:none;">
@inproceedings{Alkhatib:2017:ECW:3025453.3025974,
    author = {Alkhatib, Ali and Bernstein, Michael S. and Levi, Margaret},
    title = {Examining Crowd Work and Gig Work Through The Historical Lens of Piecework},
    booktitle = {Proceedings of the 2017 CHI Conference on Human Factors in Computing Systems},
    series = {CHI '17},
    year = {2017},
    isbn = {978-1-4503-4655-9},
    location = {Denver, Colorado, USA},
    pages = {4599--4616},
    numpages = {18},
    url = {http://doi.acm.org/10.1145/3025453.3025974},
    doi = {10.1145/3025453.3025974},
    acmid = {3025974},
    publisher = {ACM},
    address = {New York, NY, USA},
}</textarea>
</div>
</div>
</div>


----

<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
  We Are Dynamo: Overcoming Stalling and Friction in Collective Action for Crowd Workers
</span>
</div>
    </div>
  <div class="row">
    <div class="col fst-italic">CHI 2015</div>
  </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>
By lowering the costs of communication, the web promises to enable distributed collectives to act around shared issues. However, many collective action efforts never succeed: while the web's affordances make it easy to gather, these same decentralizing characteristics impede any focus towards action. In this paper, we study challenges to collective action efforts through the lens of online labor by engaging with Amazon Mechanical Turk workers. Through a year of ethnographic fieldwork, we sought to understand online workers' unique barriers to collective action. We then created Dynamo, a platform to support the Mechanical Turk community in forming publics around issues and then mobilizing. We found that collective action publics tread a precariously narrow path between the twin perils of stalling and friction, balancing with each step between losing momentum and flaring into acrimony. However, specially structured labor to maintain efforts' forward motion can help such publics take action.
      </p>
    </div>
  </div>
  <div class="row">
  <div class="col">
      <a href="https://dl.acm.org/doi/10.1145/2702123.2702508" class="btn align-text-center h-100  align-items-center d-flex justify-content-center btn-dark w-100">DOI</a>
    </div>
    <div class="col">
      <a href="/media/papers/p1621.pdf" class="btn align-text-center h-100  align-items-center d-flex justify-content-center btn-primary d-block">paper (pdf)</a>
    </div>
    <div class="col">
      <a href="http://www.wearedynamo.org" target="_blank" class="btn align-text-center h-100  align-items-center d-flex justify-content-center btn-info w-100">website</a>
    </div>
<div class="col">
<button class="btn btn-secondary h-100 w-100 citations" data-clipboard-target="#dynamo">
  copy bibtex
</button>
</div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control"  rows="5" id="dynamo"  style="font-family:monospace;font-size:9px;resize:none;">
@inproceedings{Salehi:2015:WDO:2702123.2702508,
    author = {Salehi, Niloufar and Irani, Lilly C. and Bernstein, Michael S. and Alkhatib, Ali and Ogbe, Eva and Milland, Kristy and Clickhappier},
    title = {We Are Dynamo: Overcoming Stalling and Friction in Collective Action for Crowd Workers},
    booktitle = {Proceedings of the 33rd Annual ACM Conference on Human Factors in Computing Systems},
    series = {CHI '15},
    year = {2015},
    isbn = {978-1-4503-3145-6},
    location = {Seoul, Republic of Korea},
    pages = {1621--1630},
    numpages = {10},
    url = {http://doi.acm.org/10.1145/2702123.2702508},
    doi = {10.1145/2702123.2702508},
    acmid = {2702508},
    publisher = {ACM},
    address = {New York, NY, USA},
    keywords = {activism, amazon mechanical turk, collective action, design, human computation, infrastructure},
}</textarea>
</div>
</div>
</div>


----

<div class="row">
<div class="row">
<div class="col">
<span class="fs-4 fw-bolder">
Quantified Self: Ethnography of a Digital Culture
</span>
</div>
    </div>
  <div class="row">
    <div class="row">
      <div class="col">
        <span class="fst-italic">Abstract:</span>
      </div>
    </div>
    <div class="col">
      <p>
The term "Quantified Self" refers to people who track, measure, and analyze qualitative experiences using quantitative means. While various endeavors to monitor and track the self have existed throughout history, "Quantified Self" in modern contexts refers to a form of automated self-tracking that has emerged in the last decade as a recognizable subculture defined by shared practices and worldviews. Many of these metrics are defined by affordances made and indeed popularized by technologies in wearable self-tracking in recent years, rather than the areas of interest held by the community itself. This ethnographic study surveys the Quantified Self culture to investigate the motivation of "Quantified Selfers" to track and measure their lives. From a literature review spanning historical and contemporary sources as well as participant observation, this research makes three findings: first, that lifelogging and self-tracking, deeply interconnected with one another, owe more to historical cultures than previously imagined; second, that self quantification provides introspective reflection and insight on the self; third, that incongruence between the Quantified Self culture and mainstream culture on numerous issues problematize the adoption of self-quantification technologies by those in the mainstream.
      </p>
    </div>
  </div>
  <div class="row">
    <div class="col">
      <a href="/media/papers/quantified_self.pdf" class="btn h-100  align-items-center d-flex justify-content-center btn-primary d-block">thesis (pdf)</a>
    </div>
    <div class="col">
      <a href="/media/presentations/QS.ppt" class="btn h-100  align-items-center d-flex justify-content-center btn-success d-block">presentation (ppt)</a>
    </div>
    <div class="col">
      <a href="/media/presentations/QS.pdf" class="btn h-100  align-items-center d-flex justify-content-center btn-success d-block">presentation (pdf)</a>
    </div>
<div class="col">
<button class="btn btn-secondary h-100 w-100 citations" data-clipboard-target="#quantifiedself">
  copy bibtex
</button>
</div>
  </div>
<div class="row">
<div class="col">
<textarea readonly class="form-control"  rows="5" id="quantifiedself"  style="font-family:monospace;font-size:9px;resize:none;">
@article{alkhatib2014quantified,
    title={Quantified Self: Ethnography of a Digital Culture},
    author={Alkhatib, Ali and Boellstorff, Tom},
    year={2014}
}</textarea>
</div>
</div>
</div>







[dctACM]: https://dl.acm.org/doi/fullHtml/10.1145/3404205
  "digital contact tracing article for the ACM Interactions Journal"
[dctPost]: https://ali-alkhatib.com/blog/digital-contact-tracing
  "the original digital contact tracing blog post"
[streetlevelalgosPresentation]: /papers/chi/street-level_algorithms/presentation/presentation.pdf
  "Street-Level Algorithms presentation in PDF format"
[streetlevelalgosPaper]: /papers/chi/street-level_algorithms/street-level_algorithms.pdf
  "Street-Level Algorithms paper in PDF format"
[pieceworkPaper]: /papers/chi/piecework/pn4226.pdf
  "Piecework paper in PDF format"
[pieceworkHTML]: /papers/chi/piecework/pn4226.html
  "Piecework paper in HTML format"
[pieceworkPresentation]: /papers/chi/piecework/presentation/presentation.pdf
  "Piecework presentation in PDF format"
[DynamoPaper]: /media/papers/p1621.pdf
  "We Are Dynamo paper in PDF format"
[DynamoSite]: http://www.wearedynamo.org
  "We Are Dynamo website"
[QSThesis]: /media/papers/quantified_self.pdf
  "Quantified Self paper in PDF format"
[QSppt]: /media/presentations/QS.ppt
  "Quantified Self presentation in powerpoint format"
[QSpdf]: /media/presentations/QS.pdf
  "Quantified Self presentation in PDF format"
[groundworkPaper]: //arxiv.org/pdf/1807.08189
  "Microsoft Research project white paper in PDF format"
[utopiaPDF]: /papers/chi/utopia/utopia.pdf
[utopiaYT]: https://www.youtube.com/watch?v=ClGIosevT0Y
[contact]: /contact

