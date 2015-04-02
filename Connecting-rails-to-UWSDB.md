# Connecting Rails to UWSDB 

Created by: Matt Harris (Jan 2009). Updated by: Josh Lin (Mar 2015)

This page details the steps I took to configure my Ruby on Rails application to connect to the UWSDB. Connecting to the UWSDB using linux is tricky enough, but doing it through Rails adds its own difficulties. I'm providing this as a reference to anyone else who is trying to do the same thing. As always, your mileage may vary...

Much of this process was based on http://www.cs.washington.edu/~rose/Linux2UWSDB.html.

The following instructions are essentially a combination of the two, with changes for updated versions of packages and a few minor tweaks here and there for making things work with UWSDB.

**Versions:**

* Rails 2.3.5
* Ruby 1.8.7
* Red Hat Enterprise Linux Server release 6.6

##  1. Install UnixODBC

**Install the packages**

    $ sudo yum install unixODBC unixODBC-devel

    Installed: unixODBC-devel.x86_64 0:2.2.14-14.el6  
    Already Installed: unixODBC-2.2.14-14.el6.x86_64

**Create /etc/profile.d/odbc.sh**

    export ODBCINI=/etc/odbc.ini
    export ODBCSYSINI=/etc

##  2. Install GnuTLS

There are a few dependencies to take care of first...

**Install nettle, which is needed for GnuTLS**

source: http://www.linuxfromscratch.org/blfs/view/svn/postlfs/nettle.html

    wget ftp://ftp.gnu.org/gnu/nettle/nettle-2.7.1.tar.gz
    tar -zxvf nettle-2.7.1.tar.gz
    cd nettle*
    ./configure --prefix=/usr LDFLAGS="-L/usr/lib64"
    make
    make install

**Install libgpg-error, which is needed for libgcrypt**

    wget ftp://ftp.gnupg.org/gcrypt/libgpg-error/libgpg-error-1.18.tar.bz2
    tar -jxvf libgpg-error-1.18.tar.bz2
    cd libgpg*
    ./configure --prefix=/usr/ LDFLAGS="-L/usr/local/lib"
    make
    make install

**Install Libgcrypt, which is needed for GnuTLS**

    wget ftp://ftp.gnupg.org/gcrypt/libgcrypt/libgcrypt-1.6.2.tar.bz2
    tar -jxvf libgcrypt-1.6.2.tar.bz2 
    cd libgcrypt*
    ./configure --prefix=/usr/ LDFLAGS="-L/usr/local/lib"
    make
    make install

**Install GnuTLS**

source: http://www.linuxfromscratch.org/blfs/view/svn/postlfs/gnutls.html.

Make sure install gmp.x86_64 and gmp-devel.x86_64.

Run the command below to be able to find nettle when configure GnuTLS:

    export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig/

Install:

    wget ftp://ftp.gnutls.org/gcrypt/gnutls/v3.3/gnutls-3.3.12.tar.xz
    tar -xpvf gnutls-3.3.12.tar.xz
    cd gnutls*
    ./configure
    make
    make install

##  3. Build and Compile FreeTDS

    wget ftp://mirrors.ibiblio.org/freetds/stable/freetds-stable.tgz
    tar -xvzpf freetds-stable.tgz
    cd freetds*
    ./configure \
	--disable-dependency-tracking \
	--with-tdsver=8.0 \
	--enable-msdblib \
	--enable-krb5 \
	--enable-sybase-compat \
	--with-gnutls \
	--with-unixodbc=/usr
    make
    make install

**Check compile-time settings:**

    $ tsql -C

                            Version: freetds v0.91
             freetds.conf directory: /usr/local/etc
     MS db-lib source compatibility: yes
        Sybase binary compatibility: yes
                      Thread safety: yes
                      iconv library: yes
                        TDS version: 5.0
                              iODBC: no
                           unixodbc: yes
              SSPI "trusted" logins: no
                           Kerberos: yes

**Configure FreeTDS**

    $ vi /usr/local/etc/freetds.conf

Add to the end:

    [SDBSQLC1DB1]
    host = sdbsqlc1db1.admin.washington.edu
    port = 1433
    tds version = 8.0
    encryption = required
    text size = 64512
    use ntlmv2 = yes

**Test FreeTDS**

    $ tsql -S SDBSQLC1DB1 -U "<domain>\<username>"
(You should get a "1>" prompt if all went well)

At this point, you should be able to execute queries on UWSDB from within tsql!

##  4. Make FreeTDS and unixODBC talk

**Configure an ODBC DSN**

vi /etc/odbc.ini, and add:

    [UWSDBDSN1]
    Driver          = FreeTDS
    Description     = UWSDB ODBC Connection via FreeTDS
    Servername      = SDBSQLC1DB1
    TDS Version     = 8.0
    Database        = uwsdb
    
vi /etc/odbcinst.ini, and add:

    [FreeTDS]
    Description     = ODBC Connection via FreeTDS
    Driver          = /usr/local/lib/libtdsodbc.so.0
    FileUsage       = 1

**Test UnixODBC over FreeTDS**

    $ isql UWSDBDSN1 -v '<DOMAIN>\<username>' <password>

(Note: If your password has any reserved characters like '$', be sure escape them on the command line with a backslash.)

You should see this if all goes well:

    +---------------------------------------+
    | Connected!                            |
    |                                       |
    | sql-statement                         |
    | help [tablename]                      |
    | quit                                  |
    |                                       |
    +---------------------------------------+
    SQL>

##  5. Make it work with Ruby

**Build and compile Ruby-ODBC => Use updated way below** 

    wget http://www.ch-werner.de/rubyodbc/ruby-odbc-0.9995.tar.gz
    tar -xvzpf ruby-odbc*gz
    cd ruby-odbc*[0-9]*
    ruby extconf.rb
    make
    make install

UPDATE: Change to use ruby gem and simply add in the Gemfile:

    gem "ruby-odbc"


**Test the Ruby-ODBC Module**

    $ ruby -e 'require "odbc"'

You should just get back to the command prompt. if you get a LoadError, something is amiss within this step.

**Build and Compile Rails-ODBC**

I decided to go with Rails-ODBC instead of RubyDBI because it had recently been updated and appears to work with SQL Server 2005 now. I hope. Plus, it comes in a gem.

    $ gem install activerecord-odbc-adapter

(This should install the 2.0 gem which is meant for Rails 2.x. I assume that by now you're using Rails 2. If not, use gem install odbc-rails to install the 1.5 version.)

##  6. Configure your Rails app

**Update config/database.yml**

Modify your database.yml to something similar to this:

    uwsdb:
      adapter: odbc
      dsn: UWSDBDSN1
      username: <DOMAIN>\<username>
      password: <password>
      trace: false
      convert_numeric_literals: true

**Configure application.rb to reconnect on each request**

SQL Server seems to make connections stale pretty quickly and Rails can't handle doing an automatic reconnect. I created a before_filter in ApplicationController to automatically do a reconnect on every request. This guarantees that we have a fresh connection to work with for our request. I also benchmark and log the time it takes. It would probably be better to switch this to a before_filter that does a connect and an after_filter that closes the connection, but this is what I'm doing for now (suggestions welcome):

      before_filter :verify_uwsdb_connection
	
      def verify_uwsdb_connection
        ret = ""
        time = Benchmark::realtime { ret = StudentInfo.connection.reconnect! }
        logger.info { "  \e[4;33;1mVerify UWSDB Connection (#{time.to_s[0..8]})\e[0m       StudentInfo.connection.reconnect!" }
      end

**Create a StudentDB superclass (optional)**

This is certainly optional, but I find it to be the easiest way to deal with all of the tables of the UWSDB in one Rails app. Create a new model called StudentDB:

    class StudentDB < ActiveRecord::Base

      self.abstract_class = true   # this says that this class does not have an associated table in the DB
      establish_connection :uwsdb  # any sub-classes will initiate a connection to our ODBC DSN when loaded

      set_primary_key "system_key"  # most UWSDB tables that involve students use this as primary key;
                                # we can override this individually in each subclass if it's different.

    end

Now we can create subclasses for each table in UWSDB and give them model names that make more sense, such as for student_1_v:

    class StudentRecord < StudentDB
      set_table_name "student_1_v"
      set_primary_key "system_key"

      has_one :address, :class_name => "StudentAddress", :foreign_key => "system_key"
      has_many :transcripts, :class_name => "StudentTranscript", :foreign_key => "system_key"
      has_many :majors, :class_name => "StudentMajor", :foreign_key => "system_key"
   end

**Install composite_primary_keys to handle multiple primary keys in UWSDB tables**

Since many UWSDB tables have multiple primary keys and Rails doesn't really "do" composite PK's, there's a gem plugin (see http://compositekeys.rubyforge.org/ for details)

    $ sudo gem install composite_primary_keys

Add this to your environment.rb file:

    require 'composite_primary_keys'

This allows us to work with a lot of the code tables in UWSDB. For example, sr_curric_code, which I created a Curriculum model for:

    class Curriculum < StudentDB
      set_table_name "sr_curric_code"
      set_primary_keys :curric_branch, :curric_last_yr, :curric_last_qtr, :curric_abbr
    end

** Handle reserved words in student tables**

Rails sure makes things easy, except for when you break the rules. For instance, if your database tables include a column that shares the name of a reserved word in Ruby, like "class", which is the column name in student_1_v that UWSDB uses to denote a student's class standing (e.g., freshman, sophomore, etc.). You'll find that when you try to do anything with the student_1_v table, you'll get a very unhelpful error like this:

    NoMethodError: undefined method `generated_methods' for 4:Fixnum

To solve this problem, we need to stop ActiveRecord from trying to create an instance method out of those reserved words. The only one I've run into in UWSDB is the `class` column, but there could be others. Add this to any model that accesses an offending table in UWSDB (or add it to the StudentDB superclass above).

    class << self
      def instance_method_already_implemented?(method_name)
        return true if method_name == 'class'
        super
      end
    end

(from http://groups.google.com/group/rubyonrails-talk/browse_thread/thread/871c4f63ad6884d4/f20a142c3164ec79?lnk=raot)

Done!!