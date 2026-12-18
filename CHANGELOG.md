# ChangeLog

## 0.3.1 (12/18/2026)

### Changed

- Updated the `marketing` OpenAPI document to the latest definitions.
- Updated the `recommendation` OpenAPI document to the latest definitions.

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.4 to 2.23.1 to fix CVE-2026-142546 (SNYK-JAVA-COMFASTERXMLJACKSONCORE-24426171), an inefficient algorithmic complexity vulnerability in `AsPropertyTypeDeserializer` that lets deeply nested polymorphic JSON exhaust CPU and heap, and two deserialization of untrusted data vulnerabilities (CWE-502). This also bumps transitive `com.fasterxml.jackson.core:jackson-core` from 2.22.4 to 2.23.1 to fix an inefficient algorithmic complexity vulnerability.
- Bumped transitive `io.opentelemetry:opentelemetry-api` from 1.63.0 to 1.67.0 (via Kiota) to fix a regular expression denial of service (ReDoS) vulnerability.
- Bumped transitive `com.google.guava:guava` from 33.7.2-jre to 33.8.0-jre for Error Prone and NullAway to fix an inefficient algorithmic complexity vulnerability.

## 0.3.0 (11/26/2026)

### Breaking changes

- The following operations changed signature on `MarketingClient`:
| Operation | Previous signature | New signature |
| --- | --- | --- |
| `getCampaignsAsync` | `getCampaignsAsync(String campaignName, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetCampaignStatusQueryParameterType campaignStatus, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetCampaignTargetingTypesQueryParameterType campaignTargetingTypes, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetChannelsQueryParameterType channels, String endDateRange, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetFundingStrategyQueryParameterType fundingStrategy, String limit, String offset, String startDateRange, String marketplaceId, String accessToken, RequestOptions requestOptions)` | `getCampaignsAsync(String campaignName, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetCampaignStatusQueryParameterType campaignStatus, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetCampaignTargetingTypesQueryParameterType campaignTargetingTypes, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetChannelsQueryParameterType channels, String endDateRange, com.ebay.marketingandpromotions.generated.marketing.ad_campaign.GetFundingStrategyQueryParameterType fundingStrategy, String limit, String offset, String startDateRange, com.ebay.marketingandpromotions.generated.marketing.models.MarketplaceIdEnum marketplaceId, String accessToken, RequestOptions requestOptions)` |

### Added

- The following operations were added to `MarketingClient`:
  - `activatePromotionAsync`
  - `getSellerPromotionalOffersAsync`

- Local mock servers: a base URL may use plain `http` when its host is a loopback host (`127.0.0.1`, `::1` or `localhost`) that you also pass in `allowedHosts`, for example `List.of("127.0.0.1")`. Every other host still requires `https`. `MarketingAndPromotionsConfiguration.LOOPBACK_HOSTS` lists the loopback hosts.

### Changed

- Updated the `marketing` OpenAPI document to the latest definitions.
- `MarketingAndPromotionsConfiguration.isTrustedUrl` and the auth provider apply the same rule.
- Hosts are compared lowercased and without IPv6 brackets, so `[::1]` and `::1` match.
- A rejected base URL now says whether the scheme or the host is not trusted.

## 0.2.3 (10/28/2026)

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.3 to 2.22.4 to fix CVE-2026-110879 (GHSA-m8xf-2cr7-77ph), a critical `PolymorphicTypeValidator` bypass via generic type arguments that allows arbitrary class instantiation.

## 0.2.2 (10/15/2026)

### Dependencies

- DCCOMICS-21031: Bumped transitive `com.google.guava:guava` from 33.4.0-jre to 33.7.2-jre for Error Prone and NullAway to fix CVE-2026-102554 (SNYK-JAVA-COMGOOGLEGUAVA-20825054), an allocation of resources without limits vulnerability during deserialization.

## 0.2.1 (09/25/2026)

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.2 to 2.22.3.


## 0.2.0 (09/14/2026)

### Breaking changes

#### Renamed operations

| Previous | Current |
| --- | --- |
| `MarketingClient.createItemPriceMarkdownAsync` | `MarketingClient.createItemPriceMarkdownPromotionAsync` |
| `MarketingClient.getItemPriceMarkdownAsync` | `MarketingClient.getItemPriceMarkdownPromotionAsync` |

#### Changed signatures

`MarketingClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `createEmailCampaignAsync` | `(CreateEmailCampaignRequest body, String accessToken, RequestOptions requestOptions)` | `(CreateEmailCampaignRequest body, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `findCampaignByAdReferenceAsync` | `(String inventoryReferenceId, String inventoryReferenceType, String listingId, String accessToken, RequestOptions requestOptions)` | `(String inventoryReferenceId, FindCampaignInventoryReferenceType inventoryReferenceType, String listingId, String accessToken, RequestOptions requestOptions)` |
| `getAdAsync` | `(String adId, String campaignId, String accessToken, RequestOptions requestOptions)` | `(String adId, String campaignId, AdFieldgroups fieldgroups, String accessToken, RequestOptions requestOptions)` |
| `getAdGroupsAsync` | `(String campaignId, String adGroupStatus, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(String campaignId, AdGroupStatus adGroupStatus, String limit, String offset, String accessToken, RequestOptions requestOptions)` |
| `getAdsAsync` | `(String campaignId, String adStatus, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(String campaignId, String adGroupIds, AdStatus adStatus, String limit, String listingIds, String offset, AdListFieldgroups fieldgroups, String accessToken, RequestOptions requestOptions)` |
| `getAdsByInventoryReferenceAsync` | `(String campaignId, String inventoryReferenceId, String inventoryReferenceType, String accessToken, RequestOptions requestOptions)` | `(String campaignId, String inventoryReferenceId, AdsInventoryReferenceType inventoryReferenceType, String accessToken, RequestOptions requestOptions)` |
| `getCampaignsAsync` | `(String campaignName, String campaignStatus, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(String campaignName, CampaignStatus campaignStatus, CampaignTargetingTypes campaignTargetingTypes, Channels channels, String endDateRange, FundingStrategy fundingStrategy, String limit, String offset, String startDateRange, String marketplaceId, String accessToken, RequestOptions requestOptions)` |
| `getEmailCampaignsAsync` | `(String query, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(String limit, String offset, String q, String sort, String accessToken, RequestOptions requestOptions)` |
| `getKeywordsAsync` | `(String campaignId, String keywordStatus, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(String campaignId, String adGroupIds, KeywordStatus keywordStatus, String limit, String offset, String accessToken, RequestOptions requestOptions)` |
| `getListingSetAsync` | `(String promotionId, String limit, String offset, String q, String sort, String status, String accessToken, RequestOptions requestOptions)` | `(String promotionId, String limit, String offset, String q, String sort, ItemMarkdownStatusEnum status, String accessToken, RequestOptions requestOptions)` |
| `getNegativeKeywordsAsync` | `(String campaignIds, String adGroupIds, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(String adGroupIds, String campaignIds, String limit, NegativeKeywordStatus negativeKeywordStatus, String offset, String accessToken, RequestOptions requestOptions)` |
| `getPromotionReportsAsync` | `(String marketplaceId, String limit, String offset, String promotionStatus, String accessToken, RequestOptions requestOptions)` | `(String limit, String marketplaceId, String offset, String promotionStatus, String promotionType, String q, String accessToken, RequestOptions requestOptions)` |
| `getPromotionsAsync` | `(String marketplaceId, String limit, String offset, String promotionStatus, String accessToken, RequestOptions requestOptions)` | `(String limit, String marketplaceId, String offset, String promotionStatus, String promotionType, String q, String sort, String accessToken, RequestOptions requestOptions)` |

`RecommendationClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `findListingRecommendationsAsync` | `(FindListingRecommendationRequest body, String filter, String limit, String offset, String accessToken, RequestOptions requestOptions)` | `(FindListingRecommendationRequest body, String filter, Integer limit, Integer offset, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |

Type aliases used in the table:

| Alias | Generated type |
| --- | --- |
| `AdFieldgroups` | `marketing.ad_campaign.item.ad.item.GetFieldgroupsQueryParameterType` |
| `AdGroupStatus` | `marketing.ad_campaign.item.ad_group.GetAdGroupStatusQueryParameterType` |
| `AdListFieldgroups` | `marketing.ad_campaign.item.ad.GetFieldgroupsQueryParameterType` |
| `AdStatus` | `marketing.ad_campaign.item.ad.GetAdStatusQueryParameterType` |
| `CampaignStatus` | `marketing.ad_campaign.GetCampaignStatusQueryParameterType` |
| `CampaignTargetingTypes` | `marketing.ad_campaign.GetCampaignTargetingTypesQueryParameterType` |
| `Channels` | `marketing.ad_campaign.GetChannelsQueryParameterType` |
| `FundingStrategy` | `marketing.ad_campaign.GetFundingStrategyQueryParameterType` |
| `AdsInventoryReferenceType` | `marketing.ad_campaign.item.get_ads_by_inventory_reference.GetInventoryReferenceTypeQueryParameterType` |
| `FindCampaignInventoryReferenceType` | `marketing.ad_campaign.find_campaign_by_ad_reference.GetInventoryReferenceTypeQueryParameterType` |
| `KeywordStatus` | `marketing.ad_campaign.item.keyword.GetKeywordStatusQueryParameterType` |
| `NegativeKeywordStatus` | `marketing.negative_keyword.GetNegativeKeywordStatusQueryParameterType` |
| `ItemMarkdownStatusEnum` | `marketing.models.ItemMarkdownStatusEnum` |

All generated type paths are relative to `com.ebay.marketingandpromotions.generated`.

### Added

#### `MarketingClient`

- `bulkCreateAdsByInventoryReferenceAsync`
- `bulkCreateAdsByListingIdAsync`
- `bulkCreateKeywordAsync`
- `bulkCreateNegativeKeywordAsync`
- `bulkDeleteAdsByInventoryReferenceAsync`
- `bulkDeleteAdsByListingIdAsync`
- `bulkUpdateAdsBidByInventoryReferenceAsync`
- `bulkUpdateAdsBidByListingIdAsync`
- `bulkUpdateAdsStatusAsync`
- `bulkUpdateAdsStatusByListingIdAsync`
- `bulkUpdateKeywordAsync`
- `bulkUpdateNegativeKeywordAsync`
- `bulkUpsertVideoAdsPreferencesAsync`
- `cloneCampaignAsync`
- `createAdGroupAsync`
- `createAdsByInventoryReferenceAsync`
- `createReportTaskAsync`
- `deleteAdsByInventoryReferenceAsync`
- `deleteItemPriceMarkdownPromotionAsync`
- `deleteItemPromotionAsync`
- `deleteReportTaskAsync`
- `findCampaignByAdReferenceAsync`
- `getAdGroupAsync`
- `getAdGroupsAsync`
- `getAdsByInventoryReferenceAsync`
- `getAudiencesAsync`
- `getCampaignByNameAsync`
- `getEmailPreviewAsync`
- `getEmailReportAsync`
- `getListingSetAsync`
- `getReportAsync`
- `getReportMetadataForReportTypeAsync`
- `getReportTaskAsync`
- `getReportTasksAsync`
- `suggestBidsAsync`
- `suggestBudgetAsync`
- `suggestItemsAsync`
- `suggestKeywordsAsync`
- `suggestMaxCpcAsync`
- `updateAdGroupAsync`
- `updateAdRateStrategyAsync`
- `updateBidAsync`
- `updateBiddingStrategyAsync`
- `updateCampaignBudgetAsync`
- `updateCampaignIdentificationAsync`
- `updateEmailCampaignAsync`
- `updateItemPriceMarkdownPromotionAsync`
- `updateItemPromotionAsync`
- `updateKeywordAsync`
- `updateNegativeKeywordAsync`
- `upsertVideoAdsPreferencesAsync`