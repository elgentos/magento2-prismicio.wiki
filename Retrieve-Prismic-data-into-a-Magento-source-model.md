This shows how to get data from Prismic to show in a Magento attribute in the backend. In the example, we retrieve the content type `authors` to show as a select attribute on a product;

![](https://user-images.githubusercontent.com/431360/99929773-bad2ac80-2d4e-11eb-962b-ed6f278fc3c0.png)

```php
<?php declare(strict_types=1);

namespace Elgentos\PrismicAuthors\Model\Source;

use Elgentos\PrismicIO\Block\Overview;
use Elgentos\PrismicIO\Exception\ApiNotEnabledException;
use Magento\Eav\Model\Entity\Attribute\Source\AbstractSource;
use Magento\Framework\App\Cache\Type\Config;
use Magento\Framework\Data\OptionSourceInterface;
use Magento\Framework\Exception\NoSuchEntityException;
use Magento\Framework\Serialize\Serializer\Json;

class Authors extends AbstractSource implements OptionSourceInterface
{
    /**
     * @var Overview
     */
    public $overview;
    /**
     * @var Config
     */
    public $cache;
    /**
     * @var Json
     */
    public $json;

    /** @var array */
    private $authors;

    /**
     * Authors constructor.
     * @param Overview $overview
     * @param Config $cache
     * @param Json $json
     */
    public function __construct(
        Overview $overview,
        Config $cache,
        Json $json
    )
    {
        $this->overview = $overview;
        $this->cache = $cache;
        $this->json = $json;
    }

    /**
     * Get list of all available countries
     *
     * @return array
     */
    public function getAllOptions()
    {
        return $this->toOptionArray();
    }

    /**
     * Return array of options as value-label pairs
     * @return array
     */
    public function toOptionArray()
    {
        $cacheKey = 'PRISMIC_AUTHORS';
        if ($cache = $this->cache->load($cacheKey)) {
            $authors = $this->json->unserialize($cache);
        } else {
            $authors = $this->authors
                = $this->authors ?? $this->getAuthors();

            $authors = array_map(
                function ($author) {
                    return [
                        'value' => $author->data->title,
                        'label' => $author->data->title
                    ];
                },
                $authors
            );
            $this->cache->save($this->json->serialize($authors), $cacheKey);
        }

        return $authors;
    }

    /**
     * @return array
     */
    public function getAuthors(): array
    {
        $this->overview->setDocumentType('authors');
        $requestPageSize = 100;
        $options = ['orderings' => '[my.authors.firstname]', 'pageSize' => $requestPageSize, 'page' => 1];
        $this->overview->setOptions($options);

        try {
            $documents = $this->overview->getDocuments();
            $pageSize = count($documents);
            while ($pageSize === $requestPageSize) {
                $options['page']++;
                $this->overview->setOptions($options);
                $documentsFromApi = $this->overview->getDocuments();
                $documents = array_merge($documents, $documentsFromApi);
                $pageSize = count($documentsFromApi);
            }
            return $documents;
        } catch (ApiNotEnabledException $e) {
            return [];
        } catch (NoSuchEntityException $e) {
            return [];
        }
    }
}

```