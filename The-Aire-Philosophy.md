<p> Many small business websites are being built these days 
    using Content-Management Systems that rely on a database
    to manage the content and server-side scripting to construct
    the HTML pages returned in response to HTTP requests.
    These systems can be extended by "plug-in" modules, 
    mostly written and contributed by the user community, 
    that implement an enormous number of specialized themes and
    behaviors. 
</p>
<p> These systems are attractive and easy to use,
    which has led to their being widely adopted by organizations
    that do not have an IT department to manage them. 
    This is also a source of vulnerability, as there are several
    aspects of CMS-based websites that do require expert management:
</p>
<ul>
  <li> The reliance on an external database package (such as MySQL) 
       for managing the site's content means that backup and replication
       of data is a fairly complex task, requiring careful setup and scripting.
       As a consequence, many users of CMS sites do not have adequate backup
       procedures in place.
  </li>
  <li> It can also be difficult to replicate the database in order to 
       have the same content served from multiple servers. This makes it
       hard to distribute a very-popular site among several servers to
       balance the load.
  </li>
  <li> The popularity of these packages, combined with their ability to
       incorporate user-written extension modules, makes them vulnerable
       to hacking. The underlying scripting language (usually PHP) does not
       do a very good job of protecting against cross-site scripting attacks, 
       and these are usually found in contributed modules some time 
       <em>after</em> the module is released to the public.
       These vulnerabilities are usually quickly corrected, but that 
       just sets up a cycle where hackers wait for the announcement of
       a new "security fix" and then go looking for sites to exploit 
       that have not immediately applied the upgrade containing the fix.
  </li>
  <li> There is not very much integrated intergrity-checking of the
       site's file structure, so it is often hard to determine if a hacker
       has injected malware into the site. It can go anywhere, and the
       only way to be sure a script is undamaged is to compare it with
       a copy of the original installation.
  </li>
  <li> Upgrading and applying security fixes is a difficult discipline for
       non-technical site managers. Most popular CMS's now do a fairly good
       job of pushing out upgrades and reminding site managers that they need
       to keep their software current, but there are still way too many sites
       that simply ignore all the reminders.
  </li>
  <li> CMS-based sites can be slow to respond, since they re-construct
       the HTML page on every request. This can be ameliorated by various
       page-caching strategies, but these are usually add-ons to the basic
       CMS rather than completely integrated strategies.
  </li> 
</ul>

<p> The <strong>Aire</strong> system is a CMS that is designed to integrate
    solutions to each of these issues into the core of the system. 
    Somewhat surprisinginly, there is a rather simple core architecture
    that manages to addresses all of these issues at the same time.
</p>
<p> <strong>Aire</strong> is an old Irish word
    meaning "Care" and "Guardianship."  
    Guarding your website is what this is about.
</p>
<p> <strong>Ruby</strong> is an essential component of <strong>Aire</strong>.
    As a scripting language, Ruby has a tremendous amount of power and 
    flexibility, a reasonably easy-to-learn syntax, and built-in security
    features that help control the use of contributed code without risking
    the dangers of cross-site scripting. Ruby also has an abstraction
    mechanism that makes it possible to encapsulate almost any complex
    programming structure into a simple framework.  This framework is built
    into the "Ruby-on-Aire" module that supplies the core behaviors of any
    <em>Aire</em> object.
</p>
    
<p> We will start with the least-serious issue first, since it provides the
    key that unlocks the solutions to the other issues. The issue of slow
    response time is best managed by caching intermediate results. If we
    track the dependencies of each of these results, we can continue to
    use the cached value as long none of the original data values has 
    changed.  This is essentially spreadsheet semantics.  The chief difference 
    is that the data we are tracking is not
    necessarily arranged in a rectangular array.  All Aire objects will keep
    track of the formula that is used to calculate their value, and of the
    antecedent <em>Aire</em> objects that serve as inputs to the formula. All cached
    values will be timestamped, so that it is easy to tell when an <em>Aire</em>
    object has changed and recalculate the values of the objects it depends on.
</p>
<p> We can use the cached values to address the backup and replication issues
    as well. If the cached values are stored in a serialized form that can
    easily be written to backing store or transmitted to another server over
    a network connection, then we can automatically make copies of every 
    value placed in the cache and share them (a) with a backup system, and (b)
    with other servers servicing the same website. This requires the timestamp
    to be synchronized across all servers (which can be done using the NTP
    protocol combined with unique server identifiers for disambiguation purposes.
</p>
<p> The idea of multiple servers managing the same cache of data through
    controlled replication leads to a transaction-based model for managing
    the data in the cache. This is the same kind of transaction model that
    is used in most database systems, where the response to a particular request
    may result in many different updates to different parts of a database, but
    those updates are grouped into a transaction that can be either committed 
    (if successful) or rolled back (if it failed for some reason). This means
    that the "timestamps" for our cached entries have morphed into transaction
    identifiers, and that we have mechanisms for opening new transactions,
    for committing them, for rolling them back, for serializing them across
    multiple execution threads on different machines. We also need a
    garbage-collection mechanism to remove from the cache any old transactions
    that are no longer referenceable.
</p>
<p> Once we have internalized the caching of results and the full transaction
    mechanism necessary to share the results across a distributed system, we
    are already doing most of the specialized work of a backing database. 
    The remaining features provided by a backing database are the table-based
    schema for organizing the data and the query language (SQL) for retrieving it.
    We can do without those as well. A close observation of the internals of
    existing CMS systems is that they do not generally expose the underlying
    table structure, but use it as a base to build a more flexible abstract
    structure at a higher level. And the SQL-based query language is one of
    the main entry points for cross-site scripting attacks. We are better off
    implementing the abstract structures we need directly in Ruby and using
    Ruby's collection-management architecture to handle searching and retrieval.
    This means we do not need a separate backing database. Our <em>Aire</em> objects
    live in a Ruby environment enhanced with transaction controls and automatic
    sharing and backups.
</p>
<p> Ruby also provides the key to defending against cross-site scripting 
    attacks involving user-contributed code. Remember that our <em>Aire</em> objects 
    have values computed by formulas that are Ruby methods written by the
    end user or the implementer of the module they belong to. All such 
    methods can be treated with care by Ruby: they can be marked as untrusted
    code and executed in a sandbox at a security level that prevents
    unauthorized access to other parts of the system. 
</p>
<p> In addition to the sandbox protection, the system should include an
    integrated permissions-management system similar to the one Drupal uses.
    This provides fine-grained controls over who is allowed to see and update
    each piece of content.
</p>
<p> Indeed, the very scripts that implement the system and its contributed
    modules can be considered content that can be managed (with appropriate
    permission controls) and updated using the same kind of transaction-control
    and timestamps that are used to manage the rest of the content. This helps
    make upgrading the software relatively seamless.
</p>
<p> Trust and security for both the site content and the scripts that manage it
    can be enhanced by calculating and checking hash codes for each value in
    the cache (whether it be data or code), using SHA-1 or some similar technique.
    And all <em>Aire</em> objects can be supplied with validation methods that can be used
    to verify that their contents are in the proper form.
</p>
<p> These validation and security measures, as well as the copying of cached
    values to other servers and to backing stores, should be done as much as
    possible as background tasks. There will be a background task manager that
    makes sure, every time a request is handled, that the appropriate background
    tasks are scheduled and seen to completion.
</p>
<p> -- Jens Dill, 2020-01-11</p>