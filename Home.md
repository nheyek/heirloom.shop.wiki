# Introduction
Heirloom is an online marketplace for professionally crafted products and an answer to the enshittification of modern e-commerce.

### Background

Major online marketplaces such as Amazon and Etsy increasingly resemble Temu. They're overrun with ultra-cheap, mass-produced, imported junk with deceptive AI-generated product images.

Meanwhile, it has become impossible for honest makers of quality products to thrive on these platforms. Consider Amazon. They take 15% of every sale, and achieving any level of visibility requires paying promotion fees, typically 25% of revenue. Leveraging their fulfillment service incurs yet more fees. Despite this, the Amazon seller website is incredibly buggy and seller support is effectively nonexistent.

### Vision

The objective is to create an alternative to the above. Heirloom will be a marketplace for all kinds of consumer goods, with the following distinguishing characteristics:

* Exclusivity: Only products that meet a high standard of quality and integrity will be allowed on the platform
* Product discovery: The visibility of products will be entirely based on relevance and reputation. No ads!
* Low seller overhead: Sellers will have everything they need to do business on the platform, and nothing more. This streamlined approach will allow for an industry-low commission structure

# Stack
* Back-end: TypeScript (Node/Express)
* Front-end: TypeScript (React)
* UI components: ChakraUI
* Database: PostgreSQL

# Integrations
* Cloud infrastructure: DigitalOcean (via Terraform)
* DevOps: GitHub Actions
* Authentication: Auth0
* Payments processing: Stripe