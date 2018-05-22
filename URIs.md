<div xmlns="http://www.w3.org/1999/xhtml" xmlns:xi="http://www.w3.org/2001/XInclude" data-template="templates:surround" data-template-with="templates/page.html" data-template-at="content">
    <h1 class="banner">URI Policies</h1>
    <div class="container">
    <div class="row">
        <div class="col-md-8">
            <p>Digital Syriac Coprus maintains stable <a href="terms.html#uri">URI</a>s for the texts it
                contains. The following guidelines will usually be relevant only to Digital Syriac Corpus editors and partner projects, not to ordinary users.</p>
            <h2>Entity URIs</h2>
            <p>Digital Syriac Corpus uses the following <a href="terms.html#uri">URI</a> formats to identify
                each entity (i.e. each text). Navigating to one of these URIs will display a human-readable HTML
                page, but please note that these URIs identify the entity being described and not
                the page that describes it. <table class="about-tables">
                    <thead>
                        <tr>
                            <th style="width:15%; text-align:left;">Entity Type</th>
                            <th style="text-align:left;">URI Format</th>
                            <th style="text-align:left;">Example</th>
                            <th style="text-align:left;">XPath</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                                <td>Text</td>
                                <td>
                                    <code>https://syriaccorpus.org/\d+</code>
                                </td>
                                <td>
                                    <code>http://syriaca.org/place/1</code>
                                </td>
                            <td>
                                    <code>/TEI/teiHeader/fileDesc/publicationStmt/idno[@type='URI' and
                                    starts-with(.,'https://syriaccorpus.org')]</code>
                                </td>
                        </tr>
                    </tbody>
                </table>
            </p>
            <p>URIs for each entity are displayed directly underneath the name or title of the
                entity. The entity URI may also be queried using the XPath code in the table above.
                (A TEI namespace is assumed.) </p>
            <p>The numbers at the end of the URI are essentially random and do not correspond to any
                other numbered or ordered system. Due to the process by which records are created,
                there are sometimes unassigned URIs between URI numbers.</p>
            <h2>URIs for HTML Pages</h2>
            <p>Each entry describing a Digital Syriac Corpus entity has a human-readable HTML page. While this
                page may be reached by navigating to the entity URI, the URI for the HTML page
                itself is the entity URI plus the suffix ".html". This is important for RDF
                assertions. For example, <code>http://syriaca.org/place/78.html</code> is the page
                describing the place identified by <code>http://syriaca.org/place/78</code>.</p>
            <h2>URIs for TEI Records</h2>
            <p>Each entry describing a Digital Syriac Corpus entity also has a TEI-XML record. The URI for
                this record is the entity URI plus the suffix "/tei". For example,
                    <code>https://syriaccorpus.org/1/tei</code> is the TEI record describing the
                text identified by <code>http://syriaca.org/1</code>.</p>
        </div>
    </div>
</div>
</div>