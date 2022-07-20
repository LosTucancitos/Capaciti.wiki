Ver más acerca de la sintaxis de relación en: https://mermaid-js.github.io/mermaid/#/entityRelationshipDiagram

 user ||--|| student : represented
 user ||--|| teacher : represented
 teacher o{--}o class : lectures
 student o{--}o admission : have
 student o{--}o grade : have
 class o{--}o admission : have
 admission ||--|| grade : assigned

[![](https://mermaid.ink/img/pako:eNqNk91OxCAQhV-FcL19gV5rfABvm5iRGVtiC81A3Zht393ZFmzFXSNXcPg48xcu2ngkXWviBwstw9A4JWsKxGqeq2qeVYgTkouqVkwjU5A94W8sEphOjjewfOUvVbV4ZXoIQbieTJyE3KAcJkGAgw3BeidgBx90E5KEkX4Am_efHruaMs8u8tK27pr0obrLtl-9O2BFA9i-0EZ5efaMhexgoEKS7OIuLzlSLusQzMoxyRYLPPezwJNsyzzASH2DNS9ILVMZe-tYYbWKR6M7_iGydW1RaRKRgmE7Rul0EXKfwH_C3uvCNrbCYRWPDq_e99-TfbreFjY7el36pAdimTHKp1i9Gx07kvJ0LVsEfm904xbhphEh0iPa6FnXb9AHOmmYon_-dEbXkSfKUPpbiVq-ANbXGAw)](https://mermaid.live/edit#pako:eNqNk91OxCAQhV-FcL19gV5rfABvm5iRGVtiC81A3Zht393ZFmzFXSNXcPg48xcu2ngkXWviBwstw9A4JWsKxGqeq2qeVYgTkouqVkwjU5A94W8sEphOjjewfOUvVbV4ZXoIQbieTJyE3KAcJkGAgw3BeidgBx90E5KEkX4Am_efHruaMs8u8tK27pr0obrLtl-9O2BFA9i-0EZ5efaMhexgoEKS7OIuLzlSLusQzMoxyRYLPPezwJNsyzzASH2DNS9ILVMZe-tYYbWKR6M7_iGydW1RaRKRgmE7Rul0EXKfwH_C3uvCNrbCYRWPDq_e99-TfbreFjY7el36pAdimTHKp1i9Gx07kvJ0LVsEfm904xbhphEh0iPa6FnXb9AHOmmYon_-dEbXkSfKUPpbiVq-ANbXGAw)

