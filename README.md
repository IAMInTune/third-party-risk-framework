# Third-party risk management framework

A practical way to decide which vendors to trust, what to ask them and how to keep watch. It works for a startup with 20 vendors or a company with 2,000.

Vendors hold your data, connect to your systems and keep promises you made to customers. Verizon's 2026 report found that [48% of breaches involved a third party](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds).

| Step | Question | What you leave with |
| --- | --- | --- |
| 1. Rank | How much could this vendor hurt us? | A tier: Critical, High, Medium or Low |
| 2. Review | Can we trust them with this? | A decision, with conditions if needed |
| 3. Contract | Are the promises in writing? | Signed security and privacy terms |
| 4. Onboard | Did we set it up safely? | Limited access and a named owner |
| 5. Monitor | Is it still safe? | Regular reviews and a plan for bad news |
| 6. Exit | Can we leave cleanly? | Access gone and data returned or deleted |

**Ready to start?** Copy the [vendor review worksheet](VENDOR_REVIEW.md).

## Who does what

| Role | Responsibility |
| --- | --- |
| Business owner | Explains the need, owns the relationship and lives with the risk |
| Procurement or finance | Stops payment until the review is done |
| Security | Ranks the vendor, reviews evidence and recommends a decision |
| Legal and privacy | Contract terms, data agreements and transfer rules |
| Executive | Accepts any high risk that remains, in writing |

Finance is your best early warning. A vendor nobody told you about still sends an invoice.

## 1. Rank

Answer from the top. The first yes sets the tier.

| Tier | Yes to any of these |
| --- | --- |
| **Critical** | An outage would stop our service within a day. They hold sensitive data for most customers. They have admin access to production. |
| **High** | They handle personal, health, payment or confidential data. They connect to our systems. They support a promise in a customer contract. |
| **Medium** | They hold limited internal data and don't connect to our systems. |
| **Low** | They have no data, no access and are easy to replace. |

The tier decides how much work everyone does:

| Tier | Review | Approved by | Repeat |
| --- | --- | --- | --- |
| Critical | Full review, evidence and an exit plan | Executive | Every year, plus alerts |
| High | Standard review and evidence | Head of security | Every year |
| Medium | Short questionnaire | Security team | Every 2 years |
| Low | Basic business check | Business owner | At renewal |

Rank by what the vendor can reach, not by what you pay them. A free browser add-on can see more than a six-figure consultant.

## 2. Review

**Ask for evidence first and questions second.** Good evidence answers most of a questionnaire and saves the vendor time.

| Evidence | What it tells you | What to check |
| --- | --- | --- |
| SOC 2 Type II | An independent auditor tested controls over time | Period, scope, exceptions and the auditor's opinion |
| ISO 27001 certificate | They run a certified security program | That the scope covers the product you're buying |
| Penetration test summary | Someone tried to break in | Date, scope and whether serious findings were fixed |
| CAIQ or SIG questionnaire | Their own answers in a standard format | Answers that don't match the other evidence |
| Security rating | What can be seen from outside | A prompt for questions, not proof |

### Read a SOC 2 report in 15 minutes

1. Is it Type II, and did the period end within the last 12 months?
2. Does the system description cover the product you're buying?
3. Is the auditor's opinion unqualified?
4. Which tests had exceptions, and what did management say?
5. Which of their vendors were left out of the audit?
6. What does the report say **you** must do? These are the customer-side controls, and they're easy to miss.

No report doesn't have to mean no. For a small vendor, limit the data, ask for a demo of key controls and set a shorter review date.

### Make the decision

| Decision | When |
| --- | --- |
| Approve | No serious gaps |
| Approve with conditions | Gaps have an owner, a due date and a temporary safeguard |
| Decline | A dealbreaker has no fix before launch |

Common dealbreakers for Critical and High vendors:

- No multi-factor authentication on admin access
- They won't agree to tell you about a breach
- They can't say where your data is or who else can see it
- They use your data for their own purposes and won't stop

## 3. Contract

A review shows what a vendor does today. The contract keeps it that way.

- [ ] Security requirements, not just "industry standard"
- [ ] Breach notice within a set number of hours, short enough to meet your own deadlines
- [ ] Your data is used only to provide the service
- [ ] AI training on your data is off unless you agree in writing
- [ ] A list of their subcontractors, with notice before changes
- [ ] The right to see audit reports every year
- [ ] Data returned and deleted at the end, with proof
- [ ] Uptime and recovery promises for Critical vendors

Some relationships need extra agreements. GDPR calls for a data processing agreement, HIPAA calls for a business associate agreement, and financial firms in the EU have added rules under DORA. Ask counsel which apply.

## 4. Onboard

- Give the least access that works, through single sign-on and multi-factor authentication.
- Turn on the customer-side controls listed in their SOC 2 report.
- Send their logs to the team that watches yours.
- Add the vendor to the inventory with its owner, tier, data and next review date.

## 5. Monitor

Don't wait for the yearly review if one of these happens:

- They have a breach, a long outage or a failed audit
- They're bought, sold or in financial trouble
- You send them new data or give them more access
- They add AI features or a new subcontractor

### When a vendor has a breach: the first day

1. **Confirm exposure.** What data, access and connections do they have?
2. **Protect yourself.** Limit the connection and change shared keys and passwords.
3. **Ask five questions.** What happened? Is our data involved? Is it contained? What should we do now? When is the next update?
4. **Check your own clocks.** Contracts and laws may give you only hours to tell customers or regulators.
5. **Write it down.** Record times, decisions and who made them.
6. **Follow up.** Reopen the review before you restore full access.

## 6. Exit

Plan the exit for Critical vendors before you sign.

- [ ] Accounts, keys and connections removed
- [ ] Data exported and tested
- [ ] Deletion confirmed in writing
- [ ] Equipment returned
- [ ] Inventory updated

## Risks that hide

- **Your vendor's vendors.** Ask which ones hold your data. If most of your Critical vendors run on one cloud provider, that's one shared risk.
- **Software you build on.** Open-source packages are third parties too. Keep a list of what's in your product and watch for known flaws.
- **AI inside existing tools.** A vendor you approved last year may have added AI since. Ask what it can see, whether it learns from your data and whether you can turn it off.

## Measure what matters

| Measure | Why it helps |
| --- | --- |
| Critical vendors with a current review | Shows coverage where it counts |
| Vendors found outside the process | Shows whether people skip you |
| Conditions past their due date | Shows whether gaps get fixed |
| Days from request to decision | Shows whether you're slowing the business |

If reviews take too long, people will work around them. Speed is a security control.

## Start in 90 days

| When | Do this |
| --- | --- |
| Days 1 to 30 | Build the list from finance, single sign-on and expense reports. Rank everyone. |
| Days 31 to 60 | Review Critical vendors. Add the contract checklist to new deals. |
| Days 61 to 90 | Start High vendors. Run a practice vendor breach. Report the four measures. |

## Mistakes to avoid

- Sending 300 questions to a vendor with no access to anything
- Collecting SOC 2 reports nobody reads
- Approving with conditions and never checking them
- Reviewing only new vendors while old ones keep their access

## Built on

- [NIST SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final), supply chain risk management
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework), supply chain outcomes (GV.SC)
- ISO/IEC 27001:2022, supplier and cloud controls A.5.19 to A.5.23
- [Cloud Security Alliance STAR and CAIQ](https://cloudsecurityalliance.org/star/) and the [Shared Assessments SIG](https://sharedassessments.org/sig/), standard questionnaires

The tiers, timings and checklists are my own starting points. Adjust them to your risk and have counsel review contract terms.

Product and company names belong to their owners. This project isn't affiliated with or endorsed by them.
