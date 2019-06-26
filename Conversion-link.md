## Conversion link

The crucial part of conversion is to inform that conversion happened.
This can be done by making a HTTP request to adserver.
The common way to do it is to create an image element on the page.
This image is usually a 1x1 px gif, which points to adserver resource.
The other option is to make direct API call.

Each conversion has unique conversion link.

In *basic mode* link does not have any parameters.
This link could be used as src attribute of <img> HTML element.
It could be used only once per impression.

Below is presented a sample link.
```
http://localhost:8101/conversion/6d0bd92b28aa4deb811d6f9cf8aff96b.gif
```

In *advance mode* link has placeholders which should be filled.

Below is presented a sample link.
```
http://localhost:8101/conversion/6d0bd92b28aa4deb811d6f9cf8aff96b.gif?value=value&nonce=nonce&ts=timestamp&sig=signature
```

Parameters:
- value - how much conversion is worth in dollars. This parameter is optional, if value was defined during conversion 
- nonce - unique random value, which is used to distinguish two conversions of the same type
- ts - timestamp of conversion creation
- sig - signature of passed parameters

## Preparation of the conversion link in advanced mode

### Helper methods

Function `urlSafeBase64Encode` encodes data to base64 format and replaces characters which are forbidden in URL.
```
public static function urlSafeBase64Encode($string): string
{
    return str_replace(
        [
            '/',
            '+',
            '=',
        ],
        [
            '_',
            '-',
            '',
        ],
        base64_encode($string)
    );
}
```

Function `urlSafeBase64Decode` is reverse to `urlSafeBase64Encode`. It replaces non standard base64 characters and decodes base64 string.
```
public static function urlSafeBase64Decode(string $string): string
{
    return base64_decode(
        str_replace(
            [
                '_',
                '-',
            ],
            [
                '/',
                '+',
            ],
            $string
        )
    );
}
```

### Generating conversion link

Below is code which generates conversion link.
This link must be generated for each conversion event. 
```
private const CONVERSION_LINK_TEMPLATE = 'http://localhost:8101/conversion/6d0bd92b28aa4deb811d6f9cf8aff96b.gif?value=value&nonce=nonce&ts=timestamp&sig=signature';
private const CONVERSION_SECRET = 'gKH9a3UDEGn7F71NOWfuvw';

/**
 * @param string $value conversion value in dollars. If decimal part is needed, it should be separated with a dot
 *
 * @return string conversion link
 * @throws \Exception when function random_bytes is not available
 */
private function generateLink(string $value = ''): string
{
    $uuidStart = strrpos(self::CONVERSION_LINK_TEMPLATE, '/') + 1;
    $uuid = substr(self::CONVERSION_LINK_TEMPLATE, $uuidStart, 32);
    $nonce = Utils::urlSafeBase64Encode(random_bytes(16));
    $timestamp = time();

    $signature = Utils::urlSafeBase64Encode(
        hash('sha512', $uuid.Utils::urlSafeBase64Decode($nonce).$timestamp.$value.self::CONVERSION_SECRET, true)
    );

    return str_replace(
        [
            $value ? '=value' : 'value=value&',
            '=nonce',
            '=timestamp',
            '=signature',
        ],
        [
            $value ? '='.$value : '',
            '='.$nonce,
            '='.$timestamp,
            '='.$signature,
        ],
        self::CONVERSION_LINK_TEMPLATE
    );
}
```

The constants `CONVERSION_LINK_TEMPLATE` and `CONVERSION_SECRET` should be read from conversion definition.
They are unique for each conversion.
Parameter `$value` is optional, if was defined in conversion.

### Direct api call

The direct api call from advertiser backend to adserver needs another parameter `cid`.
The `cid` parameter can be obtained during first user visit on the advertiser page.
It is advertiser responsibility to store `cid` and connect it with proper user.
The `cid` parameter should be attached to other GET parameters of advanced conversion link.