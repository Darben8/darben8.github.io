
---
layout: default
title: "Prevention-first security engineering"
author_profile: false
---

<main id="main" class="home-landing" markdown="0">

  <section class="home-hero">

    <!-- Author profile -->

    <aside class="home-profile">

      <img src="{{ site.author.avatar | relative_url }}"
           alt="{{ site.author.name }}">

      <div class="home-profile-name">
        {{ site.author.name }}
      </div>

      <p class="home-profile-bio">
        {{ site.author.bio }}
      </p>

      <div class="home-socials">
        {% for link in site.author.links %}
          <a href="{{ link.url }}">
            <i class="{{ link.icon }}" aria-hidden="true"></i>
            {{ link.label }}
          </a>
        {% endfor %}
      </div>

    </aside>

    <!-- Professional identity -->

    <div class="home-intro">

      <h1>Prevention-first security engineering.</h1>

      <p class="home-positioning">
        Cybersecurity engineer focused on
        <strong>strengthening security foundations,
        reducing exposure to threats and improving
        detection and response</strong>
        through security engineering, automation
        and applied AI.
      </p>

    
      
      <div class="home-actions">

        <a class="home-primary"
           href="{{ '/projects/' | relative_url }}">
          Explore my work &rarr;
        </a>

        {% if page.resume_url %}
          <a href="{{ page.resume_url | relative_url }}" download>
            <i class="fas fa-download" aria-hidden="true"></i>
            Download résumé
          </a>
        {% endif %}

      </div>

    </div>

  </section>

  <!-- Core security capabilities -->

  <section class="home-capabilities">

    <h2>What I bring to the table</h2>

    <p class="home-section-caption">
      My core capabilities, aligned with NIST CSF 2.0
    </p>

    <div class="home-capability-grid">

      <!-- Protect -->

      <article class="home-capability home-protect">

        <h3>
          <i class="fas fa-shield-alt" aria-hidden="true"></i>
          Protect
        </h3>

        <p>
          Reduce attack surface and prevent avoidable
          incidents through identity, endpoint, network
          and web security controls.
        </p>

        <div class="home-impact">
          <strong>80%</strong>
          <span>
            of critical vulnerability findings
            remediated within a month
          </span>
        </div>

        <a class="home-project-link"
           href="{{ '/projects/aws-cloud-security/' | relative_url }}">
          AWS Cloud Security &amp; Governance &rarr;
        </a>

      </article>

      <!-- Detect -->

      <article class="home-capability">

        <h3>
          <i class="fas fa-bullseye" aria-hidden="true"></i>
          Detect
        </h3>

        <p>
          Build and evaluate reliable threat detection
          using telemetry, threat intelligence and
          machine learning.
        </p>

        <div class="home-impact">
          <strong>30%</strong>
          <span>
            reduction in false positives and triage
            effort through SIEM improvements
          </span>
        </div>

        <a class="home-project-link"
           href="{{ '/projects/phishing-url-detection/' | relative_url }}">
          ML Phishing URL Detection &rarr;
        </a>

      </article>

      <!-- Respond -->

      <article class="home-capability">

        <h3>
          <i class="fas fa-chart-line" aria-hidden="true"></i>
          Respond
        </h3>

        <p>
          Investigate incidents and improve response
          through evidence-driven analysis and
          dependable automation.
        </p>

        <div class="home-impact">
          <strong>22s &rarr; 12s</strong>
          <span>
            SOC Copilot investigation runtime
            in project testing
          </span>
        </div>

        <a class="home-project-link"
           href="{{ '/projects/ai-soc-copilot/' | relative_url }}">
          AI SOC Investigation Copilot &rarr;
        </a>

      </article>

    </div>

    <!-- Identify & Govern -->

    <article class="home-govern">

      <div>

        <h3>
          <i class="fas fa-compass" aria-hidden="true"></i>
          Identify &amp; Govern
        </h3>

        <p>
          Understand threats and organizational risk,
          prioritize controls and guide security
          decisions around what matters most.
        </p>

      </div>

      <div class="home-govern-links">

        <a href="{{ '/projects/cti-platform/' | relative_url }}">
          Cyber Threat Intelligence Platform &rarr;
        </a>

        <a href="{{ '/projects/it-ot-risk-assessment/' | relative_url }}">
          IT/OT Security Risk Assessment &rarr;
        </a>

      </div>

    </article>

  </section>

  <!-- Career journey -->

  <section class="home-journey">

    <h2>My journey</h2>

    <ul>

      <li>
        Started in <strong>network infrastructure
        and operations</strong>, understanding how
        enterprise systems work and how to keep
        them available.
      </li>

      <li>
        Moved into <strong>security operations
        and engineering</strong>, investigating
        threats and implementing the controls
        that help prevent them.
      </li>

      <li>
        Expanded into <strong>applied AI research</strong>
        at Georgia State University, developing
        and evaluating security solutions with
        an emphasis on reliability.
      </li>

    </ul>

  </section>

</main>
