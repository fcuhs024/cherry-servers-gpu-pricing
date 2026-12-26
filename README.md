# cherry servers gpu pricing — What the Rates Include, Which GPUs You Can Actually Get, and Whether Monthly Billing Saves Money

Cherry Servers publishes some of the lowest starting GPU prices on a dedicated bare-metal page, but the advertised **“from” rate is not the whole buying decision**. Availability is the bigger catch: when Cherry’s pages were checked on 23 December 2026, the A2 was the only one among the A2, A10, A40 and A100 still showing an online configuration option; the others were on a waiting list. Delivery of a custom GPU server is also very different from the “12-minute deploy” advertised for pre-built servers.

The short version:

- Published USD starting rates run from **$0.127/hour** for a Quadro K2200 to **$2.160/hour** for an A100 80GB. The website displays EUR by default, so use its currency toggle before comparing.
- Monthly billing beats running the hourly rate continuously for most of these cards once usage exceeds roughly **584–590 hours per month**. The A100 is the exception: its threshold is about **702 hours**, and a month at 730 hours saves only about **3.8%**.
- These are older-generation NVIDIA data-center and workstation GPUs, not a broad current-generation cloud catalogue. The main dedicated GPU page tops out at A100; it does not list H100.
- You rent a physical machine dedicated to one customer, without virtualization between your operating system and the hardware. You also manage the software environment yourself.

**Affiliate disclosure:** links in this article are affiliate links. If you order through them, I may earn a commission at no extra cost to you. The recommendation logic here is based on pricing and terms, not on a hands-on benchmark: I have not rented or tested these servers.

## All Cherry Servers GPU options and published prices

The official dedicated GPU page separately lists **base bare-metal servers with an optional GPU** and **available NVIDIA GPU accelerators with “from” prices**. Both are included below so you can see the complete published range. Every purchase link opens Cherry Servers through my affiliate link; use it to reach the configurator and verify the exact GPU, region and final cart total.

| Plan or GPU option | Published specification | Starting price and billing cycle | Key difference and purchase link |
| --- | --- | ---: | --- |
| Quadro K2200 | 640 CUDA cores, 4GB GDDR5 | **$0.127/hr** or **$73.83/mo** | Cheapest entry and only 4GB VRAM; legacy card, best treated as a light or compatibility workload. [ Check K2200 availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| Quadro K4200 | 1,344 CUDA cores, 4GB GDDR5 | **$0.144/hr** or **$84.53/mo** | Slightly more CUDA cores than K2200, still only 4GB. [ Check K4200 availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| NVIDIA A2 Tensor Core | 1,280 CUDA cores, 16GB GDDR6 | **$0.218/hr** or **$127.33/mo** | Lowest-priced Tensor Core option; the most realistic starting point for a small modern model. [ Configure an A2 server](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| NVIDIA A10 Tensor Core | 9,216 CUDA cores, 24GB GDDR6 | **$0.474/hr** or **$277.13/mo** | Practical middle ground for inference, with 24GB VRAM. [ Check A10 availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| NVIDIA A16 Tensor Core | 5,120 CUDA cores, 64GB GDDR6 as listed | **$0.493/hr** or **$287.83/mo** | Advertised 64GB for only slightly more than A10, but confirm memory topology before treating it as one contiguous 64GB pool. [ Check A16 availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| NVIDIA A40 | 10,752 CUDA cores, 48GB GDDR6 | **$0.733/hr** or **$432.26/mo** | Useful 48GB single-card capacity for models that do not fit on 24GB. [ Check A40 availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| NVIDIA A100 80GB | 6,912 CUDA cores, 80GB HBM2 | **$2.160/hr** or **$1,516.00/mo** | Fastest and roomiest option on the main GPU table, with HBM2 memory; expensive and availability-constrained. [ Check A100 availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD Ryzen 7700X base server, GPU optional | 8 cores / 16 threads, up to 5.4GHz; 64GB RAM expandable to 128GB; 2×1TB NVMe; up to 1 GPU | **$0.291/hr** or **$144.61/mo** for the base server | Base hardware only; GPU cost and compatibility must be confirmed during configuration. [ Configure the Ryzen base server](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD EPYC 7402P base server, GPU optional | 24 cores / 48 threads; 64GB RAM expandable to 512GB; 2×250GB NVMe; up to 2 GPUs | **$0.291/hr** or **$144.61/mo** for the base server | Best fit on paper for CPU-heavy preprocessing and the only listed base of these three supporting two GPUs. [ Configure the EPYC base server](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| Intel Gold 6230R base server, GPU optional | 26 cores / 52 threads; 64GB RAM expandable to 384GB; 2×250GB NVMe; up to 1 GPU | **$0.291/hr** or **$144.61/mo** for the base server | More CPU threads than the Ryzen base, but only one listed GPU slot. [ Configure the Intel base server](https://www.cherryservers.com/?affiliate=0CQVNCGA) |

All three base-server rows also show **10Gbps bandwidth and 100TB/month of free traffic** on the official dedicated GPU page. The general platform specification allows RAM up to 1,024GB ECC DDR4 and NVMe storage up to 80TB, but those maxima are not included in a base price; your chosen configuration determines the actual total.

### Why another site may show you $1.19, $3.49 or $4.49 per hour

Those figures are not necessarily fabricated, and they are not directly interchangeable with the table above.

A third-party GPU tracker lists separate Cherry Servers bare-metal instances in an EU-West location: **2× RTX A4000 at $1.19/hr**, **4× RTX A4000 at $1.89/hr**, **1× A100 80GB at $3.49/hr**, and **1× H100 at $4.49/hr**. That is a different set of bundled instances from the custom dedicated-server table, which explains both the H100 appearance and the higher A100 hourly figure.

Another pricing tracker recorded an orderable A2 configuration at **$0.239/hr**, above the advertised **$0.218/hr “from” rate**, and also saw Tesla P4 availability around **$0.170/hr** in its observed listings. Tesla P4 is mentioned in Cherry’s GPU FAQs but is not in the seven-row price table above.

The practical lesson is simple: compare **checkout totals for an orderable configuration**, not a catalog “from” price against a fully bundled hourly instance. Also confirm what the accelerator figure includes. Because Cherry presents GPU “from” rates separately from GPU-optional base servers, do not assume that adding a GPU to the $144.61 base server will cost only $127.33/month total. Your cart should explicitly show the base machine, GPU, RAM, storage and any upgrades together.

## Hourly or monthly? The savings depend heavily on the card

Cherry supports hourly billing as well as fixed-period options, with monthly and yearly plans described on its dedicated GPU page. Monthly pricing is attractive for persistent inference or continuous jobs, but the discount is uneven.

The table below multiplies each hourly rate by **730 hours** as a standardized comparison. It is not a statement that Cherry defines every billing month as exactly 730 hours.

| GPU | 730 hours at hourly rate | Published monthly rate | Monthly discount at 730 hours | Monthly rate wins above roughly |
| --- | ---: | ---: | ---: | ---: |
| Quadro K2200 | $92.71 | $73.83 | 20.3% | 581 hours |
| Quadro K4200 | $105.12 | $84.53 | 19.6% | 587 hours |
| NVIDIA A2 | $159.14 | $127.33 | 20.0% | 584 hours |
| NVIDIA A10 | $346.02 | $277.13 | 19.9% | 585 hours |
| NVIDIA A16 | $359.89 | $287.83 | 20.0% | 584 hours |
| NVIDIA A40 | $535.09 | $432.26 | 19.2% | 590 hours |
| NVIDIA A100 80GB | $1,576.80 | $1,516.00 | 3.8% | 702 hours |

That A100 difference matters. On an A40, an always-on month saves about $103 against the equivalent hourly usage. On an A100, it saves $60.80. If your A100 job runs 500 hours and you can genuinely release the hardware afterward, the listed hourly rate comes to **$1,080**, well below $1,516.

The calculation only works if you can actually stop billing when the workload stops. Do not assume that shutting down the operating system, powering off the machine or ceasing to use the GPU pauses charges. Cherry’s terms should be checked for the specific plan’s billing state and minimum commitment before you rely on stopping to save money.

For a test lasting a few hours, hourly billing is conceptually better, but custom GPU delivery times can wipe out that flexibility. Paying hourly for a machine you cannot get until tomorrow is not the same as spinning up an instantly available cloud instance.

## The waiting list and deployment-time fine print

Pre-built dedicated servers are advertised as provisioning in **about 12 minutes**. That should not be read as a promise for a custom GPU build.

Cherry’s own GPU material contains three different delivery statements:

- Pre-built servers are provisioned automatically and advertised with 12-minute deployment.
- One GPU FAQ passage says deployment takes **up to 24 hours**.
- The same FAQ area also says GPU dedicated servers take **24 to 72 hours, depending on the preferred region**.

For budgeting, use the conservative **24–72-hour window** for a custom GPU machine unless the order page gives you a firmer committed date for your selected region and card.

Availability checks from 23 December 2026 found the following on the USD view:

- **A2:** displayed “Configure Server.”
- **A10, A40 and A100:** displayed a waiting-list option rather than normal configuration.
- A separate availability snapshot also described A10 and A16 as waitlisted and A40/A100 as pre-order.

These labels can change without the “from” prices changing. A low rate beside a button that only joins a queue is not equivalent to inventory you can rent today. If you need a server this afternoon, verify live stock before doing further arithmetic. If you can wait, ask support for a region-specific delivery estimate and get it in writing through the ticket or order conversation.

Cherry also lets you apply for a test server by submitting project details. That is an application reviewed by its team, not an instant free trial with guaranteed hardware.

## Which GPU makes sense for an LLM or AI workload?

VRAM is usually the first constraint. As a planning reference, DeepSeek-R1 distilled models at Q4_K_M quantization are estimated at roughly:

- **14B:** about **9.5GB** for weights plus a small allowance
- **32B:** about **20.5GB**
- **70B:** about **44GB**

Those figures are not full serving budgets. Long context windows, KV cache, larger batches and runtime overhead require additional memory.

### 4GB Quadro cards: cheap hardware, narrow modern use

The K2200 and K4200 are inexpensive ways to get a dedicated machine with a GPU, but 4GB is restrictive for current LLM work. Check driver and framework compatibility with their older architecture before ordering. Their low price is not a bargain if your model cannot fit or your software stack no longer targets them cleanly.

### A2 16GB: the best starting point if you value availability

A2 is the least expensive Tensor Core choice and, in the late-December availability check, the easiest of the headline models to order. It is a sensible candidate for smaller quantized models, embeddings, light inference and development work that fits comfortably in 16GB.

A 14B Q4 model may fit by weight arithmetic, but context headroom will be limited. Do not buy it on the assumption that “9.5GB weights” means you can fill the remaining memory with a very long context without issue.

### A10 24GB: often the better inference tier—if in stock

A10’s 24GB gives you meaningfully more breathing room than A2 for a 14B-class model and can hold a 32B Q4 model by approximate weight size, with limited context headroom at the upper end. Its listed monthly price is **$277.13**, which is $149.80 per month below A40.

For sustained serving, compare that saving against whether 24GB forces smaller batches, shorter context or more aggressive quantization. Those quality and throughput trade-offs can cost more than the RAM saving.

### A16 64GB: investigate the memory layout first

The official table lists **64GB GDDR6** and 5,120 CUDA cores at $0.493/hour or $287.83/month. On paper, that is strikingly cheap memory capacity. Before treating it as equivalent to a single 64GB GPU, confirm how the selected GPU or GPU set exposes memory to your framework, whether your workload can span devices efficiently, and what physical configuration is being sold.

A model spread across multiple GPUs is not automatically as simple or as fast as one model resident on one card. Splitting introduces setup and communication considerations, and runtime behavior depends on your serving stack.

### A40 48GB: enough for 70B Q4 weights, tight for ambitious context

The A40’s 48GB clears the roughly 44GB weight allowance for a 70B Q4 model, but leaves only a few gigabytes before context and runtime overhead. It is a reasonable candidate for constrained-context inference and workloads designed around 48GB. It is not a generous 70B production-serving budget if you expect long prompts and high concurrency.

At **$432.26/month**, it also costs only **$155.13/month more than A10**, making it attractive on memory-per-dollar grounds when available. Availability, not the specification sheet, is the obstacle.

### A100 80GB: pay for HBM2 and headroom, not just CUDA cores

A100’s **80GB HBM2** is the strongest option on the main table for a 70B Q4 model with more room for context and batching. Memory bandwidth and the data-center platform matter as well as raw capacity.

Its **$1,516/month** commitment is harder to justify for sporadic experimentation, especially with the monthly discount so small relative to hourly billing. It makes more sense for a persistent workload that genuinely needs 80GB and HBM2 characteristics. If your model fits on A40, paying nearly $1,084 more per month for A100 should buy you a measurable requirement, not just reassurance.

## What is included, and what remains your job

Cherry’s strongest differentiator is not the GPU list; it is dedicated bare-metal hardware with flexible system specifications.

The physical CPU, RAM and storage are assigned to one customer, with no virtualization overhead as described by the company. Configurations can use AMD EPYC or Intel Gold processors, with up to 128 CPU cores stated on the AI server page. The dedicated GPU page allows RAM up to 1,024GB ECC DDR4 and NVMe storage up to 80TB. For data-heavy preprocessing, retrieval-augmented generation and jobs that feed GPUs continuously, those host-system options matter more than buyers often expect.

Other published inclusions and features:

- **Free egress traffic:** generally **30–100TB per month**, depending on server. The example base configurations above list 100TB. The AI server page lists additional traffic from **$0.5/TB**, so confirm your plan’s included allowance and overage schedule.
- **DDoS protection:** enabled by default at no additional charge for common attacks. Optional network features include private subnets and additional IP options.
- **Backup storage:** Cherry promotes free backup storage and expansion up to 2TB. Elsewhere in its resource material it references **100GB of network-attached backup storage**. Check the exact allocation attached to your order rather than budgeting around 2TB for free.
- **Support:** 24/7 support is included. Cherry says technical experts aim to respond with a solution in under 15 minutes, with live chat, email, phone, Telegram and Discord available. Treat that as a stated service commitment, not a guarantee that a hardware replacement will be completed in 15 minutes.
- **Automation and access:** REST API and DevOps integrations are advertised. Access can be through SSH, remote desktop or other command-line interfaces, depending on the operating system and setup.
- **Operating systems:** Ubuntu 22.04 and 24.04, Debian 11 and 12, AlmaLinux 8, 9 and 10, OpenSUSE Leap 15, Windows Server 2019 and 2022, VMware ESXi 7 and 8, plus custom installation through IP KVM.
- **Payment:** credit cards and other conventional options are supported, and Cherry explicitly accepts cryptocurrency, including Bitcoin, Ethereum, Solana and USDC on the dedicated GPU page.

The machine is dedicated, but the service is not a fully managed AI platform. Cherry states that customers are responsible for software, applications, data, security and maintaining their environment. Framework installation, CUDA driver compatibility, container setup, model serving, application security and backups require your own operational capacity. Billing and infrastructure support do not turn into application troubleshooting merely because the machine has a GPU.

If your team wants a managed endpoint with an API key and no Linux administration, compare the total engineering time against a managed inference service. A cheaper server can become expensive when an engineer spends two days maintaining it.

## EU location, refunds, VAT and other renewal surprises

Cherry Servers is a Lithuanian provider, and reviews of its infrastructure describe data centers in **Lithuania and the Netherlands**, with EU-based data residency and ISO 27001-certified infrastructure cited by third-party coverage. Cherry’s pricing pages do not consistently specify which location holds each particular GPU. Select and confirm the data-center location in the order process; do not infer it from the company’s headquarters.

EU data residency is valuable for European teams, but it is not, by itself, a complete GDPR compliance guarantee. Your own controller obligations, subprocessors, access policies and processing agreements still matter.

Three commercial details deserve a check before payment:

**Refund window is not the same as a no-questions trial.** Cherry’s terms reportedly allow refund requests within **15 days of an order, subject to conditions**. Read those conditions before ordering on the assumption that you can benchmark freely and return the machine if performance disappoints. Confirm the refund rules for hourly plans, fixed-term plans and custom-configured hardware separately.

**Tax treatment is not stated clearly on the pricing excerpts.** The GPU pages do not explicitly establish whether the displayed figures include VAT. Businesses with a valid tax ID and private individuals can see different tax treatment, so judge affordability from the invoice total.

**Fixed-term renewal behavior needs confirmation.** Hourly, monthly and yearly options are advertised, but the pricing excerpts do not establish auto-renewal behavior for every product. Before entering payment details, check whether the service renews automatically, how cancellation is requested, whether notice is required, and whether a deposit or setup charge appears. Keep a screenshot of the configuration and cart summary for the renewal bill.

## How Cherry compares when it is not automatically the right choice

A fair comparison depends on whether you want bare metal, a particular GPU generation, or immediate on-demand capacity.

**Choose Cherry over a GPU marketplace when** you specifically want a whole physical machine, larger host RAM or NVMe configurations, predictable monthly cost for a persistent workload, and European infrastructure. RunPod- and Vast.ai-style marketplaces generally offer broader GPU variety and more immediate on-demand options; they are often the more convenient route for an unusual card, short experiment or multi-GPU burst. Their headline rental prices also are not like-for-like with a dedicated bare-metal machine that includes substantial CPU, RAM and storage.

**Look beyond Cherry when you need H100, newer architecture or guaranteed immediate A100 capacity.** GPU Mart, also sold as Database Mart, publishes a much wider monthly range with 37 plans and cards up to H100 and RTX Pro 6000 96GB. Its locations are US-only. For reference, its H100 80GB was listed at **$2,599/month on a one-month term** and **$2,099/month on 24 months**. That long-term H100 price is a very different commitment from Cherry’s hourly flexibility, and US-only hosting is a poor substitute for someone who requires EU residency.

Latitude.sh is another fair comparison for buyers who want API-first bare metal and a more global footprint, including newer GPU options such as H100 PCIe and L40S. It can be a better operational fit for teams outside Cherry’s European footprint, while Cherry’s appeal is straightforward European bare-metal customization and published entry prices.

CUDO Compute is not a realistic substitute for an individual renting one GPU right now. Its documentation states that the public on-demand platform closed on **31 March 2026**, and its cluster offering starts at **128 GPUs** through a sales request. It belongs in a different buying category.

Large-scale training across many nodes is also outside Cherry’s natural sweet spot based on the published pages. They emphasize single custom machines, up to two GPUs on the EPYC base configuration, rather than large InfiniBand-connected H100 clusters. If you need 64 or 128 GPUs training together, buy cluster infrastructure designed for that job rather than assembling separate dedicated servers and hoping the network behaves like a training fabric.

## Who should order through Cherry, and who should keep looking

Cherry is a strong candidate for three specific buyers.

The first is a European team with a steady, predictable inference workload that fits an orderable A2 or another confirmed-in-stock GPU. It gets a dedicated physical machine, large RAM and NVMe options, and a monthly bill that is easier to forecast than variable usage billing.

The second is a workload with heavy CPU, memory or storage requirements alongside moderate GPU compute. The EPYC base with up to 512GB RAM in the example configuration and support for up to two GPUs can suit data preprocessing, retrieval workloads and host-RAM-hungry pipelines better than a tiny-GPU-instance bundle.

The third is a buyer comfortable managing a Linux server and CUDA environment who values 24/7 infrastructure support, flexible payment methods and API-based administration.

Keep looking if you need a specific high-end card immediately, an H100 on the main published dedicated table, short-notice burst capacity, multi-node training, a fully managed model endpoint, or US data residency. The waiting lists and custom-deployment window are material drawbacks, not minor administrative details.

Before clicking **order**, do this five-point check in the configurator:

1. Switch the currency display and record the full price in the currency your card will be charged in.
2. Confirm the GPU shows an actual configuration control, not a waiting-list or pre-order control.
3. Verify that the cart total includes the base server, GPU, desired RAM and NVMe capacity—not just the accelerator’s “from” rate.
4. Check data-center location, estimated delivery, VAT, included traffic and backup allocation.
5. Read the exact billing, renewal, cancellation and conditional refund terms for your chosen term.

You can [👉 open Cherry Servers and verify the live GPU configurator](https://www.cherryservers.com/?affiliate=0CQVNCGA) now. The A2’s published **$127.33/month** starting point is genuinely interesting if its final configured price and current stock hold up. For A100, do not commit to $1,516/month merely because it is labeled monthly savings: unless you will use more than roughly 702 hours in the comparison month, the listed hourly arithmetic is cheaper.
