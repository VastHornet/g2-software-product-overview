[G2 Software Product Overview](https://apify.com/pratikdani/g2-software-product-overview?fpr=data)

# G2 Product Overview Actor

A powerful web scraping actor that extracts comprehensive product details from G2.com product pages. This actor provides detailed information about software products, including features, pricing, reviews, and competitive analysis.
Interested in using this scraper? Get it here: [G2 Software Product Overview](https://apify.com/pratikdani/g2-software-product-overview).

## Overview

The G2 Product Overview Actor is designed to scrape and structure detailed product information from G2.com product pages. It extracts a wide range of data points including product features, ratings, pricing plans, user reviews, and competitor information. This actor is particularly useful for market research, competitive analysis, and gathering software product intelligence.

## Features

- Complete product information extraction including description, overview, and seller details
- Detailed feature categorization and analysis with usage statistics
- Comprehensive pricing information across different tiers
- User reviews extraction with metadata
- Competitor analysis and alternatives
- Pros and cons analysis
- Rating distribution and statistics
- Social media profile information
- Multi-language support information

## Output Fields

| Field Name | Type | Description |
| --- | --- | --- |
| Features | `array` | Name of the software product |
| categories | `array` | Brief description of the product |
| claimed | `boolean` | Brief description of the product |
| competitors | `array` | Detailed product overview |
| cons_list | `array` | Detailed product overview |
| description | `string` | Overall product rating |
| discussions_count | `number` | Overall product rating |
| full_pricing_page | `link` | Total number of reviews |
| headquarters | `string` | Total number of reviews |
| input | `object` | Company headquarters location |
| languages_supported | `string` | Company headquarters location |
| logo | `link` | Year the company was founded |
| main_category | `string` | Year the company was founded |
| main_subject | `string` | Primary product category |
| overview | `string` | Primary product category |
| overview_provided_by | `string` | All categories the product belongs to |
| position_against_competitors | `string` | All categories the product belongs to |
| pricing | `array` | Detailed feature information grouped by category |
| product_name | `string` | Detailed feature information grouped by category |
| product_url | `link` | Available pricing plans and details |
| pros_list | `array` | Available pricing plans and details |
| rating | `string` | List of product advantages with occurrence count |
| rating_split | `array` | List of product advantages with occurrence count |
| reviews | `array` | List of product disadvantages with occurrence count |
| reviews_count | `number` | List of product disadvantages with occurrence count |
| seller | `string` | List of competing products with comparison links |
| seller_description | `string` | List of competing products with comparison links |
| seller_website | `link` | Recent user reviews with detailed metadata |
| social_media_profiles | `array` | Recent user reviews with detailed metadata |
| software_product_id | `string` | Distribution of ratings across star levels |
| timestamp | `string` | Distribution of ratings across star levels |
| top_alternatives | `array` | List of supported languages |
| top_alternatives_url | `link` | List of supported languages |
| url | `link` | Social media presence information |
| year_founded | `string` | Social media presence information |

## Possible Usage

1. **Market Research**

- Analyze competitor product features and pricing
- Track market trends and user sentiment
- Monitor product updates and changes
2. **Product Development**

- Identify feature gaps in the market
- Understand user pain points
- Analyze feature adoption rates
3. **Sales and Marketing**

- Generate competitive comparison reports
- Identify unique selling propositions
- Track market positioning
4. **Customer Intelligence**

- Analyze user feedback and sentiment
- Identify common use cases
- Understanding customer segments

## Example Output

```
[
  {
      "Features": [
          {
              "Category": "Conferencing Options",
              "features": [
                  {
                      "description": "Based on 1240 join.me reviews and verified by the G2 Product R&D team. Provides a live chat feed during a screen sharing session.",
                      "name": "Group Live Chat",
                      "percent": 88,
                      "review": 1240
                  },
                  {
                      "description": "Based on 1355 join.me reviews and verified by the G2 Product R&D team. Allows users to communicate via audio channels.",
                      "name": "Audio Conferencing",
                      "percent": 89,
                      "review": 1355
                  },
                  {
                      "description": "Based on 1327 join.me reviews and verified by the G2 Product R&D team. Allows users to communicate via video channels.",
                      "name": "Video Conferencing",
                      "percent": 89,
                      "review": 1327
                  }
              ]
          },
          {
              "Category": "Presenter Tools",
              "features": [
                  {
                      "description": "As reported in 1266 join.me reviews. Provides a live preview of what viewers are seeing in real-time.",
                      "name": "Live Preview",
                      "percent": 88,
                      "review": 1266
                  },
                  {
                      "description": "Blocks notifications from other applications from appearing during a screen sharing session. 1112 reviewers of join.me have provided feedback on this feature.",
                      "name": "Notifications Blocker",
                      "percent": 85,
                      "review": 1112
                  },
                  {
                      "description": "Based on 1213 join.me reviews and verified by the G2 Product R&D team. Allows users to give audience members control of cursors or tools on the shared screen.",
                      "name": "Remote Control",
                      "percent": 87,
                      "review": 1213
                  },
                  {
                      "description": "Based on 1313 join.me reviews and verified by the G2 Product R&D team. Allows presenters to relinguish presenter access to another user in a call.",
                      "name": "Switch Presenter",
                      "percent": 87,
                      "review": 1313
                  }
              ]
          },
          {
              "Category": "Application Tools",
              "features": [
                  {
                      "description": "Based on 1135 join.me reviews and verified by the G2 Product R&D team. Provides password protection to screen sharing sessions.",
                      "name": "Password Protection",
                      "percent": 87,
                      "review": 1135
                  },
                  {
                      "description": "Based on 1193 join.me reviews and verified by the G2 Product R&D team. Allows users to record screen sharing sessions for later review.",
                      "name": "Recording",
                      "percent": 87,
                      "review": 1193
                  },
                  {
                      "description": "Based on 1275 join.me reviews and verified by the G2 Product R&D team. Software is available within browsers.",
                      "name": "In-Browser Application",
                      "percent": 87,
                      "review": 1275
                  }
              ]
          },
          {
              "Category": "Collaboration Tools",
              "features": [
                  {
                      "description": "Based on 2944 join.me reviews and verified by the G2 Product R&D team. Able to share your desktop screen or an application with the rest of the conference.",
                      "name": "Screen Sharing",
                      "percent": 90,
                      "review": 2944
                  },
                  {
                      "description": "Based on 493 join.me reviews and verified by the G2 Product R&D team. Presenters can cue up a Powerpoint presentation or other slideshow for display in the conference.",
                      "name": "Presentations",
                      "percent": 90,
                      "review": 493
                  },
                  {
                      "description": "Based on 452 join.me reviews and verified by the G2 Product R&D team. Provides a virtual whiteboard for collaborative use.",
                      "name": "Whiteboarding",
                      "percent": 87,
                      "review": 452
                  },
                  {
                      "description": "Based on 487 join.me reviews and verified by the G2 Product R&D team. Conferences have a text chat feature.",
                      "name": "Live Chat",
                      "percent": 89,
                      "review": 487
                  }
              ]
          },
          {
              "Category": "Meeting Coordination",
              "features": [
                  {
                      "description": "Based on 2318 join.me reviews and verified by the G2 Product R&D team. Scheduling web meetings is streamlined, intuitive, and integrated into calendar and email software.",
                      "name": "Scheduling",
                      "percent": 85,
                      "review": 2318
                  },
                  {
                      "description": "Based on 2213 join.me reviews and verified by the G2 Product R&D team. Conferences can be recorded for future use with native functionality.",
                      "name": "Recording",
                      "percent": 86,
                      "review": 2213
                  },
                  {
                      "description": "Based on 2563 join.me reviews and verified by the G2 Product R&D team. The ability to grant users access to conferences as moderators, presenters or participants--individually or based on user role or group.",
                      "name": "Participant Permissions",
                      "percent": 86,
                      "review": 2563
                  },
                  {
                      "description": "Based on 495 join.me reviews and verified by the G2 Product R&D team. Allows users to join a conference without requiring a download or a sign-in",
                      "name": "One-Click Join",
                      "percent": 90,
                      "review": 495
                  }
              ]
          },
          {
              "Category": "Software Type",
              "features": [
                  {
                      "description": "Based on 1906 join.me reviews and verified by the G2 Product R&D team. Offers a mobile app or mobile optimized website to video conference from smartphones or tablets.",
                      "name": "Mobile",
                      "percent": 86,
                      "review": 1906
                  },
                  {
                      "description": "Based on 495 join.me reviews and verified by the G2 Product R&D team. Conferences can be launched within a browser without requiring a user to download an application to their desktop.",
                      "name": "Browser Application",
                      "percent": 90,
                      "review": 495
                  },
                  {
                      "description": "Based on 484 join.me reviews and verified by the G2 Product R&D team. Software is available as a downloadable desktop application.",
                      "name": "Desktop Application",
                      "percent": 90,
                      "review": 484
                  }
              ]
          }
      ],
      "categories": [
          "Video Conferencing",
          "Screen Sharing"
      ],
      "claimed": true,
      "competitors": [
          {
              "comparsion_link": "https://www.g2.com/compare/goto-meeting-vs-join-me",
              "name": "GoTo Meeting"
          },
          {
              "comparsion_link": "https://www.g2.com/compare/zoom-workplace-vs-join-me",
              "name": "Zoom Workplace"
          },
          {
              "comparsion_link": "https://www.g2.com/compare/skype-vs-join-me",
              "name": "Skype"
          }
      ],
      "cons_list": [
          {
              "count": "10",
              "text": "Limited Features"
          },
          {
              "count": "9",
              "text": "Expensive"
          },
          {
              "count": "6",
              "text": "Internet Dependency"
          },
          {
              "count": "5",
              "text": "Audio Issues"
          },
          {
              "count": "5",
              "text": "Limited Customization"
          }
      ],
      "description": "Get everybody on the same page, when they're not in the same room, instantly. Review documents and designs. Train staff. Demo products or just show off. join.me is a ridiculously simple screen sharing tool for meetings on the fly.",
      "discussions_count": 90,
      "full_pricing_page": "https://www.g2.com/products/join-me/pricing",
      "headquarters": "Boston, MA",
      "input": {
          "url": "https://www.g2.com/products/join-me/reviews"
      },
      "languages_supported": "German, English, French, Italian, Dutch, Portuguese, Spanish",
      "logo": "https://images.g2crowd.com/uploads/product/image/large_detail/large_detail_442a9402791d813b90f6b4a38412714f/join-me.jpg",
      "main_category": "Video Conferencing Software",
      "main_subject": "Home>Video Conferencing Software>join.me>join.me Reviews",
      "overview": "Collaborate instantly with free screen sharing, unlimited audio, and ridiculously simple video conferencing. For free.",
      "overview_provided_by": "Tiffany NguyenHead of Customer Advocacy",
      "position_against_competitors": "Product Description Get everybody on the same page, when they're not in the same room, instantly. Review documents and designs. Train staff. Demo products or just show off. join.me is a ridiculously simple screen sharing tool for meetings on the fly.  join.me is the simplest online meeting tool on the market, built to help our users show work who's boss. Try join.me for free for 14 days to see for yourself! Seller Details Seller GoTo [formerly LogMeIn] Year Founded 2003 HQ Location Boston, MA Twitter @goto 46,955 Twitter followers LinkedIn® Page www.linkedin.com 1,144 employees on LinkedIn® Description GoTo makes IT and business communications easy so its customers can do what matters most. The GoTo portfolio, which includes GoTo Connect UCaaS and CCaaS solutions, as well as GoTo Resolve, and LogMeIn Rescue, helps securely connect and support businesses to what’s most important: their teams and customers. TN Overview Provided by: Tiffany Nguyen Head of Customer Advocacy",
      "pricing": [
          {
              "package": "LITE",
              "price": "$10",
              "price_info": "user/month (billed annually)"
          },
          {
              "package": "join.me FREE",
              "price": "Free"
          },
          {
              "package": "join.me PRO",
              "price": "$20",
              "price_info": "user/month (billed annually)"
          },
          {
              "package": "BUSINESS",
              "price": "$30",
              "price_info": "user/month (billed annually)"
          }
      ],
      "product_name": "join.me",
      "product_url": "https://www.g2.com/products/join-me/reviews",
      "pros_list": [
          {
              "count": "44",
              "text": "Ease of Use"
          },
          {
              "count": "16",
              "text": "Video Conferencing"
          },
          {
              "count": "15",
              "text": "Remote Work"
          },
          {
              "count": "15",
              "text": "Screen Sharing"
          },
          {
              "count": "15",
              "text": "Team Collaboration"
          }
      ],
      "rating": "4.2",
      "rating_split": [
          {
              "rating": "5 star",
              "reviews_count": "2,516"
          },
          {
              "rating": "4 star",
              "reviews_count": "1,422"
          },
          {
              "rating": "3 star",
              "reviews_count": "392"
          },
          {
              "rating": "2 star",
              "reviews_count": "80"
          },
          {
              "rating": "1 star",
              "reviews_count": "55"
          }
      ],
      "reviews": [
          {
              "Author": "Shanice F.",
              "Author_Id": "5489260",
              "Company_Size": "Mid-Market (51-1000 emp.)",
              "Date": "2024-11-05T00:00:00.000Z",
              "Position": "Sales",
              "Review_Id": "10376211",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-10376211",
              "Stars": 5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: Organic"
              ],
              "Title": "User-friendly",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Breno M.",
              "Author_Id": "1405555",
              "Company_Size": "Enterprise (> 1000 emp.)",
              "Date": "2024-06-09T00:00:00.000Z",
              "Position": "Arquiteto de Tecnologia da Informação",
              "Review_Id": "4326938",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-4326938",
              "Stars": 4.5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: G2 invite",
                  "Incentivized Review"
              ],
              "Title": "Join.me is specifically for Videoconferences with unusual idiosyncrasy.",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Maryam A.",
              "Author_Id": "1494586",
              "Company_Size": "Information Technology and Services",
              "Date": "2024-06-09T00:00:00.000Z",
              "Position": "Software Development Engineer",
              "Review_Id": "4418269",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-4418269",
              "Stars": 4.5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: G2 invite",
                  "Incentivized Review"
              ],
              "Title": "Unbeatable Join.me for logging conferences with LogMeIn cloud stacking.",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Alwanga J.",
              "Author_Id": "4874157",
              "Company_Size": "Small-Business (50 or fewer emp.)",
              "Date": "2024-05-01T00:00:00.000Z",
              "Position": "Editorial Assistant",
              "Review_Id": "9596903",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-9596903",
              "Stars": 5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: G2 invite",
                  "Incentivized Review"
              ],
              "Title": "Finally i got my hands onto a suitable tool for my virtual meeting tool.",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Phyllis M.",
              "Author_Id": "4970616",
              "Company_Size": "Small-Business (50 or fewer emp.)",
              "Date": "2024-04-16T00:00:00.000Z",
              "Position": "Video Editing and Production Director",
              "Review_Id": "9546126",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-9546126",
              "Stars": 5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: G2 invite",
                  "Incentivized Review"
              ],
              "Title": "Creating synergy, one virtual meeting at a time with a proficient tool",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Gaurav B.",
              "Author_Id": "3730815",
              "Company_Size": "Small-Business (50 or fewer emp.)",
              "Date": "2024-04-07T00:00:00.000Z",
              "Position": "Talent Acquisition Specialist",
              "Review_Id": "9514253",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-9514253",
              "Stars": 4.5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: Organic"
              ],
              "Title": "Join.me -\"Video conferencing application to interface clients\"",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Alisa B.",
              "Author_Id": "5634438",
              "Company_Size": "Small-Business (50 or fewer emp.)",
              "Date": "2024-11-26T00:00:00.000Z",
              "Position": "Revenue Cycle specailist",
              "Review_Id": "10568189",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-10568189",
              "Stars": 5,
              "Tags": [
                  "Validated Reviewer",
                  "Review source: Organic"
              ],
              "Title": "Easy to use, ,makes connecting with other colleagues easy",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author_Id": "2019459",
              "Date": "2024-10-07T00:00:00.000Z",
              "Position": "Small-Business (50 or fewer emp.)",
              "Review_Id": "4961055",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-4961055",
              "Stars": 4.5,
              "Tags": [
                  "Validated Reviewer",
                  "Verified Current User",
                  "Review source: G2 invite",
                  "Incentivized Review"
              ],
              "Title": "Very nice and easy app to use",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "latara b.",
              "Author_Id": "5723224",
              "Company_Size": "Small-Business (50 or fewer emp.)",
              "Date": "2025-01-03T00:00:00.000Z",
              "Position": "material Handler",
              "Review_Id": "10705748",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-10705748",
              "Stars": 5,
              "Tags": [
                  "Validated Reviewer",
                  "Review source: Organic"
              ],
              "Title": "it was easy to look up friends, family , & associates by their telephone number.",
              "url": "https://www.g2.com/products/join-me/reviews"
          },
          {
              "Author": "Lisa T.",
              "Author_Id": "1010248",
              "Company_Size": "Small-Business (50 or fewer emp.)",
              "Date": "2024-05-23T00:00:00.000Z",
              "Position": "Office/Communications",
              "Review_Id": "9693424",
              "Review_url": "https://www.g2.com/products/join-me/reviews/join-me-review-9693424",
              "Stars": 4,
              "Tags": [
                  "Validated Reviewer",
                  "Review source: Organic"
              ],
              "Title": "Great for screen sharing",
              "url": "https://www.g2.com/products/join-me/reviews"
          }
      ],
      "reviews_count": 4465,
      "seller": "GoTo [formerly LogMeIn]",
      "seller_description": "GoTo makes IT and business communications easy so its customers can do what matters most. The GoTo portfolio, which includes GoTo Connect UCaaS and CCaaS solutions, as well as GoTo Resolve, and LogMeIn Rescue, helps securely connect and support businesses to what’s most important: their teams and customers.",
      "seller_website": "https://www.goto.com/",
      "social_media_profiles": [
          {
              "properties": [
                  {
                      "name": "followers",
                      "value": "46,955"
                  }
              ],
              "url": "https://twitter.com/goto",
              "vendor": "twitter"
          },
          {
              "properties": [
                  {
                      "name": "employees",
                      "value": "1,144"
                  }
              ],
              "url": "https://www.linkedin.com/company/37788/",
              "vendor": "linkedin"
          }
      ],
      "software_product_id": "join-me",
      "timestamp": "2025-01-20T10:34:02.640Z",
      "top_alternatives": [
          {
              "link": "https://www.g2.comundefined"
          },
          {
              "link": "https://www.g2.com/products/zoom-workplace/reviews",
              "name": "Zoom Workplace"
          },
          {
              "link": "https://www.g2.com/products/bluejeans-meetings/reviews",
              "name": "BlueJeans Meetings"
          }
      ],
      "top_alternatives_url": "https://www.g2.com/products/join-me/competitors/alternatives",
      "url": "https://www.g2.com/products/join-me/reviews",
      "year_founded": "2003"
  }
]
```