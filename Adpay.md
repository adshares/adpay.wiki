ADPAY
1) Kampania powinna zawierac informację jakie sa maksymalne kwoty za
    - klikniecie (cpc - cost per click) danego baneru
    - wyswietlenie (cpv - cost per view) danego baneru
    - budget - godzinny budzet danej kampani

2) Kazdy event, ktory przychodzi zawiera informacje
    - user_id - id uzytkownika
    - max kwota platnosci za konwersje (nie jest brana pod uwage kwota za click oraz wyswietlenie)
    - our_keywords - keywordy dostarczane przez adserver
    - their_keywords - keywordy dostarczane przez zewnętrzne serwery

3) Filtrowanie eventow:
   - tylko eventy z niepustym user_id sa brane pod uwage podczas kalkulacji
   - tylko eventy, ktore przechodza przez filtry kampani na our_keywords

4) Określenie jakości użytkownika (per kampania)
   a) Tworzymy table user_value z polami (user_id, max_score, user_credibility)
    user_id - id użytkownika, który klinął

    max_score - max([max_per_click, max_per_view, max_per_conversion]) ustawione dla kampani
        określa jaką maksymalną płatność w kampanii użytkownik może otrzymać
        w związku z eventami, które wykonał

    user_credibility - wiarygodność użytkonwika zwrcana z ad_usera
   b) Tabela jest zapełniana po wykoaniu płatności

5) Liczenie płatności za event
    - Ustalenie budzetu dla uzytkownika
        a) Każdemu użytkonikowi przypisujemy wagę płatności.
            - Znaleźć pięciu najbardzie podobnych użytkowników do danego użytkownika
            [poprzez odpytanie serwera ADUSER]
            - Waga płatności to średnia arytmetyczna z iloczynu max_score*user_credibility
            z pięciu najbardzie podobnych użytkowników
        b) Określenie budżetu dla użytkownika
            Do każdego z 50% użytkowników z najlepszymi wagami do płatności przypisujemy
            część budżetu kampani, który jest wprostproporcjonalny do wagi płatności danego użytkownika
        c) Określenie płatności za event
            Każdy event użytkownika jest opłacony będzie wyłącnzie z budżetu użytkownika.
            Płatność za event będzie wprostproporcjonalna do ilości danego eventu oraz
            max kwoty płatności za dany event.

6. **get_payemnts** - get events payments from specific hour

Request
<pre>
{ 'timestamp':timestamp }
</pre>
Response
<pre>
{
    'payments':[
        {'event_id':event_id1, 'amount':pay_amount1},
        {'event_id':event_id2, 'amount':pay_amount2},
     ]
}
</pre>

7. **add_events** - notify about event

Request
<pre>
    [
    {
        "event_id": 1029,
        "banner_id": "24309404525f4125a16d255c49681129",
        "keywords": {
            "tid": "ca2581794c8b30890d18a33b89984959",
            "screen_width": 1920,
            "screen_height": 1080,
            "inframe": "no",
            "host": "website.priv",
            "path": "website.priv\/",
            "context_lorem ipsum": 1,
            "context_lipsum": 1,
            "context_lorem": 1,
            "context_ipsum": 1,
            "context_text": 1,
            "context_generate": 1,
            "context_generator": 1,
            "context_facts": 1,
            "context_information": 1,
            "context_what": 1,
            "locale": "pl",
            "browser_name": "chrome",
            "browser_version": "60.0",
            "platform_name": "win",
            "platform_version": "10",
            "device_type": "desktop",
            "geo_continent_code": "EU",
            "geo_country_code": "DE",
            "geo_country_code3": "DEU",
            "geo_country_name": "Germany",
            "geo_region": "05",
            "geo_city": "Frankfurt Am Main",
            "geo_postal_code": "60314",
            "geo_latitude": 50.11370086669922,
            "geo_longitude": 8.711899757385254
        },
        "paid_amount": 0,
        "user_id": "ca2581794c8b30890d18a33b89984959",
        "publisher_id": "asdasd"
    }
]
</pre>

Response
<pre>
{'result':True}
</pre>

8. **campaign_delete** - delete campaigns

Request
<pre>
[
    camapaign_id1, 
    camapaign_id2
]
</pre>

Response
<pre>
{'result':True}
</pre>

9. **campaign_update** - create or update campaign

Request
<pre>
[
    {
        "campaign_id": "adshares2.priv\/662223a0ca9a45e69d2012a874bfd260",
        "advertiser_id": "adshares2.priv\/1",
        "time_start": 1506337992,
        "time_end": 1508929992,
        "filters": {
            "require": [
                {
                    "keyword": "platform_name",
                    "filter": {
                        "type": "=",
                        "args": "linux"
                    }
                }
            ],
            "exclude": []
        },
        "banners": [
            {
                "banner_id": "d9cb085e668b48eebf3a5a0e90a3af65",
                "keywords": {
                    "banner_size": "250x250",
                    "type": "image"
                }
            },
            {
                "banner_id": "fc19fe00bf8e47a1a6e36e08a59aacfe",
                "keywords": {
                    "banner_size": "468x60",
                    "type": "image"
                }
            }
        ]
    },
]
</pre>

Response
<pre>
{'result':True}
</pre>