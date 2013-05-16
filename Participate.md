# Participate

## Submitting a change

Send patches to **ryu-devel@lists.sourceforge.net**.  
Please *don&apos;t* use 'pull request' on github. We expect you to send a patch
in Linux kernel development style. If you are not familiar with it, please
read the following document:

http://lxr.linux.no/source/Documentation/SubmittingPatches

Please check your changes with PEP 8 and run unit tests to make sure that they
don&apos;t break the existing features. The following command does both for
you:

```shell
$ cd ryu/
$ ./run_tests.sh
```

Of course, you are encouraged to add unit tests when you add new features
(it&apos;s not a must though).


## Python version and libraries


- Python 2.6+ As RHEL 6 adopted python 2.6, features only for 2.7+ should be
  avoided.

- standard library + widely used library Basically widely used == OpenStack
  adopted As usual there are exceptions. eventlet. Or python binding library
  for other component.


## Coding style guide

- PEP 8

  As python is used, PEP 8 is would be hopefully mandatory for
  http://www.python.org/dev/peps/pep-0008/

- pylint

  Although pylint is useful for finding bugs, but pylint score not very
  important for now because we&apos;re still at early development stage.

- Google python style guide is very helpful

  http://google-styleguide.googlecode.com/svn/trunk/pyguide.html  
  Guidelines derived from Guido&apos;s Recommendations

<table>
<tr>
<th>Type</th><th>Public</th><th>Internal</th>
</tr>

<tr>
<td>Packages</td>
<td>lower_with_under</td>
<td></td>
</tr>

<tr>
<td>Modules</td>
<td>lower_with_under</td>
<td>_lower_with_under</td>
</tr>

<tr>
<td>Classes</td>
<td>CapWords</td>
<td>_CapWords</td>
</tr>

<tr>
<td>Exceptions</td>
<td>CapWords</td>
<td></td>
</tr>

<tr>
<td>Functions</td>
<td>lower_with_under()</td>
<td>_lower_with_under()</td>
</tr>

<tr>
<td>Global/Class Constants</td>
<td>CAPS_WITH_UNDER</td>
<td>_CAPS_WITH_UNDER</td>
</tr>

<tr>
<td>Global/Class Variables</td>
<td>lower_with_under</td>
<td>_lower_with_under</td>
</tr>

<tr>
<td>Instance Variables</td>
<td>lower_with_under</td>
<td>_lower_with_under (protected) or __lower_with_under (private)</td>
</tr>

<tr>
<td>Method Names</td>
<td>lower_with_under()</td>
<td>_lower_with_under() (protected) or __lower_with_under() (private)</td>
</tr>

<tr>
<td>Function/Method Parameters</td>
<td>lower_with_under</td>
<td></td>
</tr>

<tr>
<td>Local Variables</td>
<td>lower_with_under</td>
<td></td>
</tr>
</table>

- OpenStack Nova style guide

  https://github.com/openstack/nova/blob/master/HACKING.rst


## Reference

- Python Essential Reference, 4th Edition [Amazon]
  * Paperback: 717 pages
  * Publisher: Addison-Wesley Professional; 4 edition (July 19, 2009)
  * Language: English
  * ISBN-10: 0672329786
  * ISBN-13: 978-0672329784

- The Python Standard Library by Example (Developer&apos;s Library)
  * Paperback: 1344 pages
  * Publisher: Addison-Wesley Professional; 1 edition (June 11, 2011)
  * Language: English
  * ISBN-10: 0321767349
  * ISBN-13: 978-0321767349
