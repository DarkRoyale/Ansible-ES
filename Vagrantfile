# -*- mode: ruby -*-
# vi: set ft=ruby :

require 'yaml'

# PATHS AND CONFIG
PROJECT_DIR = File.expand_path(File.dirname(__FILE__))

cfg = YAML.load_file(File.join(PROJECT_DIR, 'cluster.yml'))

def to_wsl(path)
  path.tr('\\', '/').sub(%r{\A([A-Za-z]):}) { "/mnt/#{Regexp.last_match(1).downcase}" }
end

WSL_DIR = to_wsl(PROJECT_DIR)

pub_key = File.read(File.join(PROJECT_DIR, 'keys', 'lab.pub')).strip

ENV['VAGRANT_DEFAULT_PROVIDER'] ||= 'vmware_desktop'

# TOPOLOGY: FROM NUMBERS TO MACHINE LIST
subnet   = cfg['subnet']
machines = []

(1..cfg['es_nodes']).each do |i|
  machines << {
    name:   "es-#{i}",
    ip:     "#{subnet}.#{10 + i}",
    group:  i <= cfg['es_master_count'] ? 'es_master' : 'es_data',
    memory: cfg['es_memory'],
    cpus:   cfg['es_cpus'],
  }
end

(1..cfg.fetch('haproxy_nodes', 0)).each do |i|
  machines << {
    name: "haproxy-#{i}", ip: "#{subnet}.#{20 + i}", group: 'haproxy',
    memory: cfg['haproxy_memory'], cpus: cfg['haproxy_cpus'],
  }
end

(1..cfg.fetch('mon_nodes', 0)).each do |i|
  machines << {
    name: "mon-#{i}", ip: "#{subnet}.#{30 + i}", group: 'mon',
    memory: cfg['mon_memory'], cpus: cfg['mon_cpus'],
  }
end

# GENERATE inventory/lab/hosts.yml
es_groups = {}
extra     = {}

machines.each do |m|
  target = %w[es_master es_data].include?(m[:group]) ? es_groups : extra
  target[m[:group]] ||= { 'hosts' => {} }
  target[m[:group]]['hosts'][m[:name]] = { 'ansible_host' => m[:ip] }
end

children = {}
children['es'] = { 'children' => es_groups } unless es_groups.empty?
children.merge!(extra)

inventory = {
  'all' => {
    'children' => children,
    'vars' => {
      'ansible_user'                 => 'vagrant',
      'ansible_ssh_private_key_file' => "#{WSL_DIR}/keys/lab",
      'ansible_python_interpreter'   => '/usr/bin/python3',
    },
  },
}

File.binwrite(
  File.join(PROJECT_DIR, 'inventory', 'lab', 'hosts.yml'),
  "# ЗГЕНЕРОВАНО Vagrantfile — не редагувати руками\n" + inventory.to_yaml
)

# MACHINE
Vagrant.configure("2") do |config|
  config.vm.box              = cfg['box']
  config.vm.box_check_update = false
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vbguest.auto_update = false if Vagrant.has_plugin?("vagrant-vbguest")

  if Vagrant.has_plugin?("vagrant-hostmanager")
    config.hostmanager.enabled         = true
    config.hostmanager.manage_host     = false
    config.hostmanager.manage_guest    = true
    config.hostmanager.include_offline = true
  end

  machines.each_with_index do |m, idx|
    config.vm.define m[:name] do |node|
      node.vm.hostname = m[:name]
      node.vm.network "private_network", ip: m[:ip]

      node.vm.provider "vmware_desktop" do |v|
        v.clone_directory  = cfg['vm_dir']
        v.linked_clone     = true
        v.gui              = false
        v.vmx["memsize"]   = m[:memory].to_s
        v.vmx["numvcpus"]  = m[:cpus].to_s
      end

      node.vm.provider "virtualbox" do |vb|
        vb.memory       = m[:memory]
        vb.cpus         = m[:cpus]
        vb.linked_clone = true
      end

      node.vm.provision "shell", privileged: false, inline: <<-SHELL
        mkdir -p ~/.ssh && chmod 700 ~/.ssh
        touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
        grep -qxF '#{pub_key}' ~/.ssh/authorized_keys \
          || echo '#{pub_key}' >> ~/.ssh/authorized_keys
      SHELL

      if idx == machines.size - 1 && Vagrant.has_plugin?("vagrant-hostmanager")
        node.vm.provision :hostmanager
      end
    end
  end
end


