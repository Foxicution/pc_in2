# Procurli - Founding Backend Engineer Interview

Hi there! Welcome to your technical interview with Procurli. We're excited to
have you here and to spend some time working through a problem that's core to
our mission.

## The Mission: The Procurement OS

At Procurli, we're building a **Procurement OS** to automate the world’s most
manual industry. A single purchase involves a long tail of documents and
communications: the initial Purchase Order (PO), the supplier's Invoice, the
Packing List with the shipment, the internal Goods Received Note (GRN), and a
dozen emails back and forth.

Today, this is chaos. Data is siloed, and matching these items is a painful,
manual process. Our goal is to build an intelligent "central nervous system"
that understands the entire lifecycle of a purchase—from order to
payment—turning this unstructured chaos into a single, unified source of truth.

## Your Challenge Today

**Your task is to design a system that can ingest various procurement documents
and communications, and link them to the correct underlying purchase
transaction.**

We want to see how you think about building a scalable and resilient backend
system. This is a design-focused session. We're more interested in your
approach, trade-offs, and reasoning than in a perfectly polished,
production-ready solution. Think of us as your new teammates, and walk us
through how you would build the core of our platform.

---

## The Task: Design a Transaction Lifecycle Engine

Using the provided mock data (`data.jsonl`), please design and partially
implement a solution. We'll want to cover a few key areas:

1. **Data Modeling:** How would you structure this data? A purchase transaction
   has a lifecycle (e.g., Ordered -> Shipped -> Received -> Invoiced). How would
   you model this in a database like **MongoDB** to link a PO with its related
   invoices, packing lists, GRNs, and emails? What schemas would you define?

2. **The Matching & Ingestion Logic:** This is the core of the problem. When a
   new document or email arrives, how do you determine which transaction it
   belongs to?
   - What are the key identifiers you would look for in each document type?
   - An email might reference an _invoice number_ but not the PO number. How
     would your system resolve this?
   - How do you handle exceptions, like a price mismatch on an invoice or a
     quantity discrepancy on a GRN?

3. **System Architecture:** Sketch out the high-level components. How does data
   get into your system? Is this a single monolithic service or a set of
   microservices (e.g., one for ingestion, one for matching, one for API)? What
   role would message queues or event-driven patterns play?

4. **API Design:** Our automation agents will need to query the status of an
   order. Design a simple API endpoint (using **FastAPI** principles) that could
   answer the question: _"What is the complete status of the transaction related
   to PO-2025-08-05-003?"_ The response should be a consolidated view of all
   related documents and communications.

5. **Implementation:** Write some **Python** code to demonstrate a key part of
   your proposed solution. This could be the matching algorithm, a data model
   using Pydantic, or the FastAPI endpoint itself.

## Provided Resources

- **`data.jsonl`**: A file containing mock data. Each line is a JSON object with
  a `type` field:
  - `purchase_order`: The initial order.
  - `invoice`: The bill from the supplier. It should reference a PO.
  - `packing_list`: A document from the supplier detailing the contents of a
    shipment.
  - `goods_received_note`: An _internal_ document confirming what was received.
  - `email`: A communication related to the transaction.

### What You Can Assume (To Save Time)

- **Don't worry about parsing files (PDF, XML, etc.).** You can assume you have
  a reliable function, `extract_text_from_document(document_bytes) -> str`, that
  gives you the raw text. Your job is to work with the data _after_ it's been
  extracted.
- **We're not testing your frontend skills.** Focus entirely on the backend
  architecture and logic.

---

## What We're Looking For

This exercise is designed to see how you align with our engineering needs. We'll
be looking for:

- **Systems Design & Data Fundamentals:** Do you make sensible, scalable choices
  for your data models and architecture? Can you justify your trade-offs (e.g.,
  NoSQL vs. SQL, message queue vs. direct call)?
- **Problem Solving & Product Intuition:** How do you approach an ambiguous,
  multi-faceted problem? Do you consider the real-world messiness of the data
  and design for it?
- **Python & API Expertise:** Is your code clean, logical, and effective? Do you
  follow good practices in your API and data modeling?
- **Ownership & Autonomy:** How do you take a high-level goal ("automate
  procurement") and drive it toward a concrete, buildable solution?
- **Clear Communication:** How well can you explain your ideas and thought
  process?

Don't worry about getting everything perfect. Start by exploring the data, ask
us questions, and tell us what you're thinking.

**Ready to get started?**
