---
layout: page
title: Exploring Economics
description: Interactive explainers on what money is, how banks create it, and what happens if money is issued in step with production.
img: assets/img/exploring-economics.png
importance: 3
category: work
github: https://github.com/emmanuelatindama/exploring-economics
_styles: >
  .ee-lede p {
    font-size: 1.05rem;
  }
  .ee-lede em {
    font-style: normal;
    font-weight: 600;
    color: var(--global-text-color);
  }
  .ee-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1rem;
    margin: 2rem 0 1rem;
  }
  .ee-card {
    background-color: var(--global-card-bg-color);
    border: 1px solid var(--global-divider-color);
    border-radius: 8px;
    padding: 1.1rem 1.25rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .ee-card h3 {
    margin: 0;
    font-size: 1.05rem;
    font-weight: 600;
    color: var(--global-text-color);
  }
  .ee-card p {
    margin: 0;
    color: var(--global-text-color-light);
  }
  /* The link closes the card, so the eye lands on it after the hook. It is
     underlined rather than colour-only, and pushed to the bottom so cards of
     unequal text length still line their calls-to-action up. */
  .ee-card a.ee-go {
    margin-top: auto;
    align-self: flex-start;
    font-weight: 600;
    text-decoration: underline;
    text-underline-offset: 2px;
  }
---

<div class="ee-lede" markdown="1">

Ask where money comes from and most people will say the government prints it.
Mostly, it doesn't. Most money today is a number a commercial bank typed into
your account when somebody took out a loan, and it <em>disappears</em> again
when the loan is repaid. Money is defined by what it does, not what it is
made of, and how much of it exists, compared with how much there is to buy,
sets the price of everything.

This project builds that picture up from barter and bank balance sheets, then
tests an old and appealing idea: create money exactly when goods are created,
so there is always just enough to buy them. Every claim links to its source,
and the simulations run live in your browser.

</div>

<div class="ee-grid">

  <div class="ee-card">
    <h3>What money actually is</h3>
    <p>
      Shells, gold, paper and database entries have all been money. What they
      share is four jobs: medium of exchange, unit of account, store of value
      and standard of deferred payment. Three traders who can't barter show
      why a single $10 note changes everything.
    </p>
    <a class="ee-go" href="{{ '/exploring-economics/#what-is-money' | relative_url }}">Check out what money is →</a>
  </div>

  <div class="ee-card">
    <h3>Banks create money by lending</h3>
    <p>
      The textbook says banks lend out your deposits. The Bank of England
      says the opposite: the loan creates the deposit. Step through two
      banks' balance sheets and watch $50 of money appear and then vanish.
    </p>
    <a class="ee-go" href="{{ '/exploring-economics/#banks' | relative_url }}">Check out how banks create money →</a>
  </div>

  <div class="ee-card">
    <h3>How money circulates</h3>
    <p>
      Money flows from households to firms and back, through banks and
      governments, and every dollar gets spent several times a year. One
      line of accounting, MV = PY, ties the amount of money to the price of
      everything.
    </p>
    <a class="ee-go" href="{{ '/exploring-economics/#circulation' | relative_url }}">Check out the circular flow →</a>
  </div>

  <div class="ee-card">
    <h3>Money issued against production</h3>
    <p>
      Create $x whenever 10 lb of meat is produced, so there is never too
      little money (poverty amid plenty) or too much (inflation). Versions of
      this idea run from Adam Smith to Friedman. Simulate it against gold,
      bitcoin and the printing press.
    </p>
    <a class="ee-go" href="{{ '/exploring-economics/#issuance' | relative_url }}">Check out the simulation →</a>
  </div>

  <div class="ee-card">
    <h3>When output outgrows money</h3>
    <p>
      Gold and bitcoin can't keep up with a growing economy, so prices must
      fall. Is that harmless "good deflation" or the road to a debt spiral?
      The historical evidence says: it depends, and the page shows on what.
    </p>
    <a class="ee-go" href="{{ '/exploring-economics/#slow-money' | relative_url }}">Check out gold and bitcoin →</a>
  </div>

</div>
