#### Twitter Results

### Twitter : Evaluating language identification performance 

From [Evaluating language identification performance](https://blog.twitter.com/2015/evaluating-language-identification-performance)

#### Precision dataset

Note that the precision_oriented dataset had 69000 tweets but we only could actually download 51567 tweets.

##### Train/Test 85/15 split all labels, no text normalization, minimum 500 examples per label

Labels with fewer than 500 examples were excluded.

|Info|Value|
|----|-----|
|Train|44352|
|Test|6654|
|Labels(44)|ar,bn,ckb,de,el,en,es,fa,fr,gu,he,hi,hi-Latn,hy,id,it,ja,ka,km,kn,lo,ml,mr,my,ne,nl,pa,pl,ps,pt,ru,sd,si,sr,sv,ta,te,th,und,ur,vi,zh-CN,zh-TW|
|Accuracy|0.85813046|

###### Confusion Matrix

|          |        am|        ar|        bn|       ckb|        de|        el|        en|        es|        fa|        fr|        gu|        he|        hi|   hi-Latn|        hy|        id|        it|        ja|        ka|        km|        kn|        lo|        ml|        mr|        my|        ne|        nl|        pa|        pl|        ps|        pt|        ru|        sd|        si|        sr|        sv|        ta|        te|        th|       und|        ur|        vi|     zh-CN|     zh-TW|         N|   class %|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|        en|         0|         0|         0|         0|         2|         0|       173|         1|         0|         1|         0|         0|         0|         0|         0|         2|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         2|         0|         0|         0|         1|         0|         0|         0|       205|         0|         0|         0|         0|       388|  0.445876|
|     zh-TW|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        37|         0|         0|         7|        58|       102|  0.568627|
|   hi-Latn|         0|         0|         0|         0|         0|         0|         2|         1|         0|         0|         0|         0|         0|        55|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        33|         0|         0|         0|         0|        92|  0.597826|
|        id|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|        61|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        36|         0|         0|         0|         0|        98|  0.622449|
|     zh-CN|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        23|         0|         0|        62|         5|        91|  0.681319|


##### Train/Test 85/15 split all labels, no text normalization but skip the und label

The und label marked undefined tweets which could match several languages.

|Info|Value|
|----|-----|
|Train|34546|
|Test|5183|
|Labels(43)|ar,bn,ckb,de,el,en,es,fa,fr,gu,he,hi,hi-Latn,hy,id,it,ja,ka,km,kn,lo,ml,mr,my,ne,nl,pa,pl,ps,pt,ru,sd,si,sr,sv,ta,te,th,ur,vi,zh-CN,zh-TW|
|Accuracy|0.9488713|

###### Confusion Matrix

|          |        am|        ar|        bn|       ckb|        de|        el|        en|        es|        fa|        fr|        gu|        he|        hi|   hi-Latn|        hy|        id|        it|        ja|        ka|        km|        kn|        lo|        ml|        mr|        my|        ne|        nl|        pa|        pl|        ps|        pt|        ru|        sd|        si|        sr|        sv|        ta|        te|        th|        ur|        vi|     zh-CN|     zh-TW|         N|   class %|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|   hi-Latn|         0|         0|         0|         0|         0|         0|        11|         6|         0|         0|         0|         0|         1|        71|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         2|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        92|  0.771739|
|        sd|         0|        15|         0|         0|         0|         0|         1|         0|         2|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        83|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|       102|  0.813725|
|        pt|         0|         0|         0|         0|         1|         0|         3|        15|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|       107|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|       127|  0.842520|
|        es|         0|         0|         0|         0|         0|         0|        15|       166|         0|         1|         0|         0|         0|         4|         0|         3|         2|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         4|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|       195|  0.851282|
|        fr|         0|         0|         0|         0|         0|         0|         8|         7|         0|        89|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|       104|  0.855769|

This model can be found in the release directory if you want to try it yourself.

##### Train/Test 85/15 split all labels, with text normalization, minimum 500 examples per label

Ran a python script to attempt to normalize tweet text to remove markup, hashtags, etc.

|Info|Value|
|----|-----|
|Train|44080|
|Test|6614|
|Labels(44)|ar,bn,ckb,de,el,en,es,fa,fr,gu,he,hi,hi-Latn,hy,id,it,ja,ka,km,kn,lo,ml,mr,my,ne,nl,pa,pl,ps,pt,ru,sd,si,sr,sv,ta,te,th,und,ur,vi,zh-CN,zh-TW|
|Accuracy|0.86815846|

##### Train/Test 85/15 split all labels, with text normalization but skip the und label

|Info|Value|
|----|-----|
|Train|34540|
|Test|5183|
|Labels(43)|ar,bn,ckb,de,el,en,es,fa,fr,gu,he,hi,hi-Latn,hy,id,it,ja,ka,km,kn,lo,ml,mr,my,ne,nl,pa,pl,ps,pt,ru,sd,si,sr,sv,ta,te,th,ur,vi,zh-CN,zh-TW|
|Accuracy|0.95504534|

#### Recall

##### Train/Test 85/15 split all labels, no text normalization, minimum 500 examples per label

Initial data had 72000 of 87585 tweets from recall_oriented.

|Info|Value|
|----|-----|
|Train|71196|
|Test|10682|
|Labels (67)|am, ar, bg, bn, bo, bs, ca, ckb, cs, cy, da, de, dv, el, en, es, et, eu, fa, fi, fr, gu, he, hi, hi-Latn, hr, ht, hu, hy, id, is, it, ja, ka, km, kn, ko, lo, lv, ml, mr, my, ne, nl, no, pa, pl, ps, pt, ro, ru, sd, si, sk, sl, sr, sv, ta, te, th, tl, tr, uk, ur, vi, zh-CN, zh-TW|
|Accuracy|0.9246396|

###### Confusion Matrix for 5 least accurate.

|          |        am|        ar|        bg|        bn|        bo|        bs|        ca|       ckb|        cs|        cy|        da|        de|        dv|        el|        en|        es|        et|        eu|        fa|        fi|        fr|        gu|        he|        hi|   hi-Latn|        hr|        ht|        hu|        hy|        id|        is|        it|        ja|        ka|        km|        kn|        ko|        lo|        lv|        ml|        mr|        my|        ne|        nl|        no|        pa|        pl|        ps|        pt|        ro|        ru|        sd|        si|        sk|        sl|        sr|        sv|        ta|        te|        th|        tl|        tr|        uk|        ur|        vi|     zh-CN|     zh-TW|         N|   class %|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|        hr|         0|         0|         1|         0|         0|        62|         0|         0|         0|         0|         0|         1|         0|         0|         3|         0|         0|         0|         0|         2|         0|         0|         0|         0|         0|       136|         1|         0|         0|         1|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         1|         0|         0|         0|         1|         6|         2|         0|         0|         0|         0|         2|         0|         0|         0|         0|         0|         0|       221|  0.615385|
|        bs|         0|         0|         0|         0|         0|       133|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         3|         0|         1|         1|         0|         0|         0|         0|        59|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         1|         0|         0|         0|         0|        12|         1|         0|         0|         1|         0|         1|         0|         0|         0|         0|         0|         0|       214|  0.621495|
|        da|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        53|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|        24|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        79|  0.670886|
|        sr|         0|         0|         2|         0|         0|        17|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        10|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         2|         0|         0|         0|         2|        97|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|       132|  0.734848|
|     zh-TW|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         2|         0|         0|         1|         0|         0|         1|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         1|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         1|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|        14|        92|       118|  0.779661|

See model in releases.

##### Train/Test 85/15 split all labels, with text normalization, minimum 500 examples per label

Initial data had 72000 of 87585 tweets from recall_oriented.

|Info|Value|
|----|-----|
|Train|71187|
|Test|10680|
|Labels (67)|am, ar, bg, bn, bo, bs, ca, ckb, cs, cy, da, de, dv, el, en, es, et, eu, fa, fi, fr, gu, he, hi, hi-Latn, hr, ht, hu, hy, id, is, it, ja, ka, km, kn, ko, lo, lv, ml, mr, my, ne, nl, no, pa, pl, ps, pt, ro, ru, sd, si, sk, sl, sr, sv, ta, te, th, tl, tr, uk, ur, vi, zh-CN, zh-TW|
|Accuracy|0.9238764|

###### Confusion Matrix for 5 least accurate.

|          |        am|        ar|        bg|        bn|        bo|        bs|        ca|       ckb|        cs|        cy|        da|        de|        dv|        el|        en|        es|        et|        eu|        fa|        fi|        fr|        gu|        he|        hi|   hi-Latn|        hr|        ht|        hu|        hy|        id|        is|        it|        ja|        ka|        km|        kn|        ko|        lo|        lv|        ml|        mr|        my|        ne|        nl|        no|        pa|        pl|        ps|        pt|        ro|        ru|        sd|        si|        sk|        sl|        sr|        sv|        ta|        te|        th|        tl|        tr|        uk|        ur|        vi|     zh-CN|     zh-TW|         N|   class %|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|        hr|         0|         0|         0|         0|         0|        78|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         2|         0|         0|         2|         0|         1|         0|         0|         1|       116|         1|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         1|         0|         0|         0|         1|        10|         5|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|       221|  0.524887|
|        bs|         0|         0|         0|         0|         0|       125|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         2|         1|         0|         0|         0|         0|        50|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         2|         0|         0|         0|         0|         3|        14|        12|         0|         0|         1|         0|         1|         0|         0|         0|         0|         0|         0|       214|  0.584112|
|        da|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        55|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        20|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         3|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|        79|  0.696203|
|     zh-TW|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         1|         0|         0|         1|         0|        30|        82|       117|  0.700855|
|        sr|         0|         0|         1|         0|         0|        18|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         9|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         0|         3|         0|         0|         0|         2|        98|         0|         0|         0|         0|         1|         0|         0|         0|         0|         0|         0|       132|  0.742424|

#### Uniform

##### Train/Test 85/15 split all labels, no text normalization, minimum 500 examples per label

|Info|Value|
|----|-----|
|Train|76442|
|Test|11467|
|Labels (13)|ar, en, es, fr, id, ja, ko, pt, ru, th, tl, tr, und|
|Accuracy|0.9098282|

##### Train/Test 85/15 split all labels, with text normalization, minimum 500 examples per label

|Info|Value|
|----|-----|
|Train|74854|
|Test|11228|
|Labels (13)|ar, en, es, fr, id, ja, ko, pt, ru, th, tl, tr, und|
|Accuracy|0.9291058|