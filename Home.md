# Vítejte na TurrisGadgets wiki!

## POZOR, přečtěte si sekci použití

Vzhledem k faktu, že ještě není hotová ani základní sada funkcionalit, soustředím se na vývoj a dokumentaci zveřejním spolu s první beta verzí, kterou očekávám na přelomu ledna a února 2016.
Zároveň rosím o jakoukoliv zpětnou vazbu, jelikož FW začal vznikat na základě mé konkrétní úzce specializované potřeby a mám tedy dost omezený přesah do ostatních oblastí. Pokud máte jakýkoliv nápad co a jak by mělo být přidáno, prosím napište mi.

### Díky a přeji všem úspěšný start do roku 2016

## Instalace
https://www.nuget.org/packages/Pospa.NET.TurrisGadgets

## Použití
K rozchození je nutné do App manifestu přidat sekci povolující komunikaci po sériové lince:
```xml
  <Capabilities>
    <DeviceCapability Name="serialcommunication">
      <Device Id="any">
        <Function Type="name:serialPort" />
      </Device>
    </DeviceCapability>
  </Capabilities>
```