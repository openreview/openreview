# How do I find a venue id?

A venue id is the id of the venue's group, for example `ICLR.cc/2024/Conference`. There are a few ways to find it.

1. **From your Program Chair Console.** If you are a Program Chair, open your [Program Chair Console](../hosting-a-venue-on-openreview/navigating-your-venue-pages.md#program-chair-console). Its URL has the form `https://openreview.net/group?id=<venue id>/Program_Chairs`, so the venue id is everything between `id=` and `/Program_Chairs`. For example, the console at `https://openreview.net/group?id=ICLR.cc/2024/Conference/Program_Chairs` belongs to the venue `ICLR.cc/2024/Conference`. The **Workflow Configuration** link in the console opens your [Workflow Timeline](../hosting-a-venue-on-openreview/navigating-your-venue-pages.md#workflow-timeline), whose URL ends in the venue id: `https://openreview.net/group/edit?id=<venue id>`.
2. **From the venue homepage.** The venue id is the part of the URL after `group?id=` and before any `#`. For example, the ICLR 2024 homepage is [https://openreview.net/group?id=ICLR.cc/2024/Conference#tab-accept-oral](https://openreview.net/group?id=ICLR.cc/2024/Conference#tab-accept-oral), and its venue id is `ICLR.cc/2024/Conference`.

{% hint style="info" %}
If you are having trouble with your venue id, make sure it has no trailing slash (`ICLR.cc/2024/Conference/` is incorrect).
{% endhint %}
